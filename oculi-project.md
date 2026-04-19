# Projeto Oculi — Documentação Técnica

> **Objetivo**: Transformar a câmera do celular Android em webcam virtual no macOS, utilizável em Zoom, Meet, OBS, Chrome e qualquer app que consome `AVFoundation`. Projeto pessoal de aprendizado com foco em qualidade técnica sobre atalhos.

---

## Índice

1. [Arquitetura geral](#1-arquitetura-geral)
2. [Decisões técnicas e trade-offs](#2-decisões-técnicas-e-trade-offs)
3. [Parte 1 — Android (Oculi Server)](#parte-1--android-oculi-server)
4. [Parte 2 — macOS (Oculi Client)](#parte-2--macos-oculi-client)
5. [Integração e testes end-to-end](#5-integração-e-testes-end-to-end)
6. [Roadmap de evolução](#6-roadmap-de-evolução)
7. [Referências técnicas](#7-referências-técnicas)

---

## 1. Arquitetura geral

### 1.1 Visão de alto nível

```
┌──────────────────────────────────────────────────────────────┐
│                    ANDROID (Oculi Server)                     │
│                                                               │
│  ┌─────────┐   ┌─────────────┐   ┌────────────┐             │
│  │ CameraX │──▶│ MediaCodec  │──▶│ RTSP       │             │
│  │ Preview │   │ H.264 HW    │   │ Server     │             │
│  └─────────┘   └─────────────┘   └─────┬──────┘             │
│                                         │                     │
└─────────────────────────────────────────┼─────────────────────┘
                                          │
                                  Rede local (WiFi)
                                   ou USB (adb reverse)
                                          │
┌─────────────────────────────────────────┼─────────────────────┐
│                     macOS (Oculi Client) │                     │
│                                          ▼                     │
│  ┌──────────────────────┐      ┌───────────────────┐          │
│  │ Host App (.app)      │      │ Camera Extension  │          │
│  │                      │      │ (.systemextension)│          │
│  │ • SwiftUI            │      │                   │          │
│  │ • FFmpegKit (RTSP)   │◀────▶│ • Registra device │          │
│  │ • VideoToolbox       │ IPC  │ • Entrega frames  │          │
│  │ • Configuração       │      │   ao sistema      │          │
│  └──────────────────────┘      └─────────┬─────────┘          │
│                                           │                    │
└───────────────────────────────────────────┼────────────────────┘
                                            │
                                   CoreMediaIO (CMIO)
                                            │
                            ┌───────────────┼───────────────┐
                            ▼               ▼               ▼
                        ┌──────┐        ┌──────┐       ┌──────┐
                        │ Zoom │        │ Meet │       │ OBS  │
                        └──────┘        └──────┘       └──────┘
```

### 1.2 Componentes

| Componente | Plataforma | Linguagem | Responsabilidade |
|-----------|-----------|-----------|-----------------|
| Oculi Server | Android 8+ | Kotlin | Capturar câmera, codificar em H.264, servir via RTSP |
| Oculi Client (Host) | macOS 13+ | Swift | Conectar ao RTSP, decodificar, enviar frames via IPC |
| Camera Extension | macOS 13+ | Swift | Registrar webcam virtual no sistema, entregar frames ao CMIO |

### 1.3 Fluxo de dados

```
Sensor CMOS (Android)
    │ RAW Bayer
    ▼
ISP (Image Signal Processor)
    │ YUV 4:2:0 NV21
    ▼
CameraX → MediaCodec (hardware encoder)
    │ H.264 NAL units
    ▼
RtspServerCamera2 (pedroSG94)
    │ RTSP sinalização + RTP/UDP payload
    ▼  [rede WiFi ou USB]
FFmpegKit no macOS
    │ H.264 NAL units demuxados
    ▼
VideoToolbox decoder (hardware)
    │ CVPixelBuffer (YUV ou BGRA)
    ▼
IPC (XPC / CFMessagePort)
    │ CMSampleBuffer
    ▼
CMIOExtensionStream.send(sampleBuffer)
    │
    ▼
AVCaptureDevice "Oculi Cam" visível pro sistema
```

---

## 2. Decisões técnicas e trade-offs

### 2.1 Protocolo de streaming: RTSP + RTP

Alternativas consideradas:

| Protocolo | Latência LAN | Complexidade | Debugabilidade | Decisão |
|-----------|-------------|--------------|----------------|---------|
| RTSP + RTP | 100-200ms | Média | Alta (VLC, ffmpeg, tcpdump) | ✅ Escolhido |
| WebRTC | 50-100ms | Alta | Baixa | ❌ Overkill pra LAN |
| RTP puro | 50-150ms | Baixa | Média | ❌ Sem controle de sessão |
| MJPEG/HTTP | 200-500ms | Muito baixa | Alta | ❌ Qualidade ruim, banda alta |

**Racional**: RTSP é padrão da indústria de câmeras IP. Qualquer ferramenta fala RTSP (VLC, ffplay, OpenCV, OBS). Skills transferíveis. Latência adequada pra uso de webcam.

### 2.2 Codec: H.264 (AVC)

- Encoder hardware em 100% dos Android modernos (MediaCodec)
- Decoder hardware no macOS via VideoToolbox
- H.265 daria ~50% menos banda, mas ganho não compensa complexidade extra
- AV1 ainda não universal em hardware mobile

### 2.3 Bibliotecas

**Android**:
- **CameraX** (1.3.4) — abstração moderna sobre Camera2
- **RootEncoder** (`com.github.pedroSG94.RootEncoder:library:2.5.6`) — servidor RTSP + MediaCodec integrados
- Justificativa: implementar RTSP server do zero é 2000+ linhas de código delicado

**macOS**:
- **FFmpegKit** — cliente RTSP + demuxer H.264 via Swift Package Manager
- **VideoToolbox** (framework nativo) — decodificação H.264 hardware-accelerated
- **CMIOExtension** (framework nativo, macOS 13+) — registro da webcam virtual
- **SwiftUI** — UI declarativa

### 2.4 Target mínimo

- **Android**: API 26 (Android 8 Oreo) — cobre ~95% dos devices ativos
- **macOS**: 13 Ventura ou superior — requisito da API CMIOExtension moderna

---

## Parte 1 — Android (Oculi Server)

### 3. Setup do projeto

#### 3.1 Pré-requisitos

- Android Studio Hedgehog (2023.1.1) ou superior
- JDK 17
- Celular Android 8+ com modo desenvolvedor ativado
- WiFi compartilhado entre celular e Mac

#### 3.2 Criação do projeto

```
Android Studio → New Project → Empty Views Activity
  Name: OculiServer
  Package name: com.pleno.oculiserver
  Language: Kotlin
  Minimum SDK: API 26 (Android 8.0)
  Build configuration language: Kotlin DSL (build.gradle.kts) ou Groovy (build.gradle)
```

Este documento assume **Groovy** (`build.gradle`). Se o seu projeto usa `.kts`, a sintaxe muda ligeiramente mas os conceitos são idênticos.

#### 3.3 Configuração do `settings.gradle`

Adicionar o repositório JitPack (onde mora a biblioteca RootEncoder):

```gradle
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
        maven { url 'https://jitpack.io' }  // CRÍTICO — RootEncoder vive aqui
    }
}
```

#### 3.4 `build.gradle` (Module: app)

```gradle
plugins {
    id 'com.android.application'
    id 'org.jetbrains.kotlin.android'
}

android {
    namespace 'com.pleno.oculiserver'
    compileSdk 34

    defaultConfig {
        applicationId "com.pleno.oculiserver"
        minSdk 26
        targetSdk 34
        versionCode 1
        versionName "1.0"
    }

    buildFeatures {
        viewBinding true
    }

    compileOptions {
        sourceCompatibility JavaVersion.VERSION_17
        targetCompatibility JavaVersion.VERSION_17
    }

    kotlinOptions {
        jvmTarget = '17'
    }
}

dependencies {
    // AndroidX
    implementation 'androidx.core:core-ktx:1.13.1'
    implementation 'androidx.appcompat:appcompat:1.7.0'
    implementation 'com.google.android.material:material:1.12.0'
    implementation 'androidx.constraintlayout:constraintlayout:2.1.4'

    // CameraX (preview futuro quando integrarmos IA)
    def camerax_version = "1.3.4"
    implementation "androidx.camera:camera-core:${camerax_version}"
    implementation "androidx.camera:camera-camera2:${camerax_version}"
    implementation "androidx.camera:camera-lifecycle:${camerax_version}"
    implementation "androidx.camera:camera-view:${camerax_version}"

    // RootEncoder — RTSP + H.264 encoding
    implementation 'com.github.pedroSG94.RootEncoder:library:2.5.6'

    // Coroutines
    implementation 'org.jetbrains.kotlinx:kotlinx-coroutines-android:1.8.1'
}
```

### 4. AndroidManifest.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <!-- Permissões obrigatórias -->
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
    <uses-permission android:name="android.permission.WAKE_LOCK" />

    <!-- Features de hardware -->
    <uses-feature android:name="android.hardware.camera" android:required="true" />
    <uses-feature android:name="android.hardware.camera.autofocus" android:required="false" />

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/Theme.OculiServer"
        android:usesCleartextTraffic="true">

        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:screenOrientation="landscape"
            android:configChanges="orientation|screenSize|keyboardHidden">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

**Notas**:
- `usesCleartextTraffic="true"` — RTSP interno não usa TLS
- `screenOrientation="landscape"` — simplifica orientação do vídeo
- `WAKE_LOCK` — mantém tela ligada durante streaming

### 5. Presets de qualidade

#### 5.1 Arquivo `StreamPreset.kt`

```kotlin
package com.pleno.oculiserver

/**
 * Presets de streaming: pontos no triângulo qualidade/latência/banda.
 *
 * PERFORMANCE: otimizado pra latência e consumo de bateria
 * BALANCED:    padrão, bom pra uso geral
 * QUALITY:     melhor qualidade, maior custo
 */
enum class StreamPreset(
    val label: String,
    val width: Int,
    val height: Int,
    val fps: Int,
    val bitrateBps: Int,       // bits por segundo
    val iFrameIntervalSec: Int  // keyframe a cada N segundos
) {
    PERFORMANCE(
        label = "Desempenho",
        width = 854, height = 480,          // 480p
        fps = 30,
        bitrateBps = 2_000_000,              // 2 Mbps
        iFrameIntervalSec = 1
    ),
    BALANCED(
        label = "Equilibrado",
        width = 1280, height = 720,         // 720p
        fps = 30,
        bitrateBps = 4_000_000,              // 4 Mbps
        iFrameIntervalSec = 2
    ),
    QUALITY(
        label = "Qualidade",
        width = 1920, height = 1080,        // 1080p
        fps = 30,
        bitrateBps = 8_000_000,              // 8 Mbps
        iFrameIntervalSec = 2
    );

    fun summary(): String =
        "${width}x${height} @ ${fps}fps • ${bitrateBps / 1_000_000} Mbps"
}
```

#### 5.2 Matriz de decisão (referência)

| Parâmetro | Impacto | Ajuste |
|-----------|---------|--------|
| Resolução | CPU, banda, qualidade visual | Usar a menor que atende ao caso |
| FPS | CPU, bateria, banda | 30 padrão; 60 só se movimento rápido |
| Bitrate | Qualidade, banda | Controla qualidade muito mais que resolução |
| GOP (I-frame interval) | Latência de join, recuperação | 1-2s pra LAN |
| Codec | Compressão, compat | H.264 universal |

### 6. Layout XML

#### 6.1 `res/layout/activity_main.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.coordinatorlayout.widget.CoordinatorLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="@android:color/black"
    tools:context=".MainActivity">

    <!-- Preview da câmera (RootEncoder usa OpenGlView) -->
    <com.pedro.library.view.OpenGlView
        android:id="@+id/surfaceView"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:keepScreenOn="true" />

    <!-- Overlay de status no topo -->
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:padding="16dp"
        android:background="#80000000">

        <TextView
            android:id="@+id/tvStatus"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Parado"
            android:textColor="#FFFFFF"
            android:textSize="14sp"
            android:textStyle="bold" />

        <TextView
            android:id="@+id/tvUrl"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="4dp"
            android:text="—"
            android:textColor="#00E5FF"
            android:textSize="16sp"
            android:textStyle="bold"
            android:typeface="monospace" />

        <TextView
            android:id="@+id/tvStats"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="4dp"
            android:text=""
            android:textColor="#FFFFFF"
            android:textSize="12sp"
            android:typeface="monospace" />
    </LinearLayout>

    <!-- Seletor de presets (lateral esquerda) -->
    <LinearLayout
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="start|center_vertical"
        android:layout_marginStart="16dp"
        android:orientation="vertical">

        <com.google.android.material.button.MaterialButton
            android:id="@+id/btnPerf"
            style="@style/Widget.MaterialComponents.Button.OutlinedButton"
            android:layout_width="140dp"
            android:layout_height="wrap_content"
            android:text="Desempenho"
            android:textColor="#FFFFFF"
            app:strokeColor="#FFFFFF" />

        <com.google.android.material.button.MaterialButton
            android:id="@+id/btnBalanced"
            style="@style/Widget.MaterialComponents.Button.OutlinedButton"
            android:layout_width="140dp"
            android:layout_height="wrap_content"
            android:layout_marginTop="8dp"
            android:text="Equilibrado"
            android:textColor="#FFFFFF"
            app:strokeColor="#FFFFFF" />

        <com.google.android.material.button.MaterialButton
            android:id="@+id/btnQuality"
            style="@style/Widget.MaterialComponents.Button.OutlinedButton"
            android:layout_width="140dp"
            android:layout_height="wrap_content"
            android:layout_marginTop="8dp"
            android:text="Qualidade"
            android:textColor="#FFFFFF"
            app:strokeColor="#FFFFFF" />
    </LinearLayout>

    <!-- FAB de start/stop -->
    <com.google.android.material.floatingactionbutton.FloatingActionButton
        android:id="@+id/fabStream"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="end|bottom"
        android:layout_margin="24dp"
        android:contentDescription="Start/Stop"
        android:src="@android:drawable/ic_media_play"
        app:backgroundTint="#E91E63"
        app:tint="#FFFFFF" />

</androidx.coordinatorlayout.widget.CoordinatorLayout>
```

### 7. MainActivity.kt

```kotlin
package com.pleno.oculiserver

import android.Manifest
import android.content.pm.PackageManager
import android.os.Bundle
import android.util.Log
import android.view.SurfaceHolder
import android.widget.Toast
import androidx.appcompat.app.AppCompatActivity
import androidx.core.app.ActivityCompat
import androidx.core.content.ContextCompat
import com.pedro.common.ConnectChecker
import com.pedro.library.rtspserver.RtspServerCamera2
import com.pleno.oculiserver.databinding.ActivityMainBinding
import java.net.NetworkInterface

class MainActivity : AppCompatActivity(), ConnectChecker, SurfaceHolder.Callback {

    companion object {
        private const val TAG = "OculiServer"
        private const val RTSP_PORT = 8554
        private const val STREAM_PATH = "/live"
        private val REQUIRED_PERMISSIONS = arrayOf(Manifest.permission.CAMERA)
        private const val REQ_PERMISSIONS = 100
    }

    private lateinit var binding: ActivityMainBinding
    private lateinit var rtspServer: RtspServerCamera2

    private var currentPreset: StreamPreset = StreamPreset.BALANCED
    private var isStreaming = false

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        rtspServer = RtspServerCamera2(binding.surfaceView, this, RTSP_PORT)
        binding.surfaceView.holder.addCallback(this)

        setupUI()
        updatePresetButtons()
        updateStatusDisplay()

        if (!hasPermissions()) {
            ActivityCompat.requestPermissions(this, REQUIRED_PERMISSIONS, REQ_PERMISSIONS)
        }
    }

    // ─── UI ────────────────────────────────────────────────────────

    private fun setupUI() {
        binding.btnPerf.setOnClickListener { selectPreset(StreamPreset.PERFORMANCE) }
        binding.btnBalanced.setOnClickListener { selectPreset(StreamPreset.BALANCED) }
        binding.btnQuality.setOnClickListener { selectPreset(StreamPreset.QUALITY) }
        binding.fabStream.setOnClickListener {
            if (isStreaming) stopStream() else startStream()
        }
    }

    private fun selectPreset(preset: StreamPreset) {
        if (isStreaming) {
            Toast.makeText(this, "Pare o stream antes de mudar preset", Toast.LENGTH_SHORT).show()
            return
        }
        currentPreset = preset
        updatePresetButtons()
        updateStatusDisplay()
    }

    private fun updatePresetButtons() {
        val buttons = mapOf(
            StreamPreset.PERFORMANCE to binding.btnPerf,
            StreamPreset.BALANCED to binding.btnBalanced,
            StreamPreset.QUALITY to binding.btnQuality
        )
        buttons.forEach { (preset, button) ->
            button.setBackgroundColor(
                if (preset == currentPreset) 0xFFE91E63.toInt() else 0x00000000
            )
        }
    }

    private fun updateStatusDisplay() {
        binding.tvStatus.text = if (isStreaming) "🔴 TRANSMITINDO" else "⚪ Parado"
        binding.tvUrl.text = if (isStreaming) {
            "rtsp://${getLocalIp()}:$RTSP_PORT$STREAM_PATH"
        } else {
            "Preset: ${currentPreset.label} — ${currentPreset.summary()}"
        }
    }

    // ─── Streaming ─────────────────────────────────────────────────

    private fun startStream() {
        if (!hasPermissions()) {
            Toast.makeText(this, "Permissão de câmera necessária", Toast.LENGTH_LONG).show()
            return
        }

        val videoReady = rtspServer.prepareVideo(
            currentPreset.width,
            currentPreset.height,
            currentPreset.fps,
            currentPreset.bitrateBps,
            currentPreset.iFrameIntervalSec,
            0  // rotation (0, 90, 180, 270)
        )

        // Áudio off neste MVP
        val audioReady = rtspServer.prepareAudio(0, 0, false)

        if (!videoReady) {
            Toast.makeText(this, "Falha ao preparar vídeo", Toast.LENGTH_LONG).show()
            return
        }

        rtspServer.startStream(STREAM_PATH)
        isStreaming = true
        binding.fabStream.setImageResource(android.R.drawable.ic_media_pause)
        updateStatusDisplay()

        Log.i(TAG, "Stream iniciado: rtsp://${getLocalIp()}:$RTSP_PORT$STREAM_PATH")
    }

    private fun stopStream() {
        if (rtspServer.isStreaming) rtspServer.stopStream()
        isStreaming = false
        binding.fabStream.setImageResource(android.R.drawable.ic_media_play)
        updateStatusDisplay()
        binding.tvStats.text = ""
    }

    // ─── SurfaceHolder.Callback ────────────────────────────────────

    override fun surfaceCreated(holder: SurfaceHolder) {}

    override fun surfaceChanged(holder: SurfaceHolder, format: Int, width: Int, height: Int) {
        if (!rtspServer.isOnPreview && hasPermissions()) {
            rtspServer.startPreview()
        }
    }

    override fun surfaceDestroyed(holder: SurfaceHolder) {
        if (rtspServer.isStreaming) rtspServer.stopStream()
        if (rtspServer.isOnPreview) rtspServer.stopPreview()
    }

    // ─── ConnectChecker callbacks ──────────────────────────────────

    override fun onConnectionStarted(url: String) {
        Log.d(TAG, "Cliente conectando: $url")
    }

    override fun onConnectionSuccess() {
        runOnUiThread {
            Toast.makeText(this, "Cliente conectado!", Toast.LENGTH_SHORT).show()
        }
    }

    override fun onConnectionFailed(reason: String) {
        runOnUiThread {
            Log.e(TAG, "Falha conexão: $reason")
            Toast.makeText(this, "Falha: $reason", Toast.LENGTH_LONG).show()
        }
    }

    override fun onNewBitrate(bitrate: Long) {
        runOnUiThread {
            binding.tvStats.text = "Bitrate real: ${bitrate / 1000} kbps"
        }
    }

    override fun onDisconnect() {
        runOnUiThread { binding.tvStats.text = "" }
    }

    override fun onAuthError() {}
    override fun onAuthSuccess() {}

    // ─── Helpers ───────────────────────────────────────────────────

    private fun hasPermissions(): Boolean =
        REQUIRED_PERMISSIONS.all {
            ContextCompat.checkSelfPermission(this, it) == PackageManager.PERMISSION_GRANTED
        }

    override fun onRequestPermissionsResult(
        requestCode: Int,
        permissions: Array<out String>,
        grantResults: IntArray
    ) {
        super.onRequestPermissionsResult(requestCode, permissions, grantResults)
        if (requestCode == REQ_PERMISSIONS && hasPermissions()) {
            if (!rtspServer.isOnPreview) rtspServer.startPreview()
        } else {
            Toast.makeText(this, "Câmera é obrigatória", Toast.LENGTH_LONG).show()
        }
    }

    /**
     * Retorna IP da interface WiFi (descarta loopback, VPN e IPv6).
     */
    private fun getLocalIp(): String {
        try {
            val interfaces = NetworkInterface.getNetworkInterfaces()
            for (intf in interfaces) {
                if (!intf.isUp || intf.isLoopback) continue
                // Filtrar interfaces de VPN (tun, tap, wg) — importante se você usa WireGuard
                val name = intf.name.lowercase()
                if (name.startsWith("tun") || name.startsWith("tap") || name.startsWith("wg")) continue

                for (addr in intf.inetAddresses) {
                    if (!addr.isLoopbackAddress && addr.hostAddress?.contains(":") == false) {
                        return addr.hostAddress ?: "?"
                    }
                }
            }
        } catch (e: Exception) {
            Log.e(TAG, "Erro obtendo IP", e)
        }
        return "?.?.?.?"
    }

    override fun onPause() {
        super.onPause()
        if (isStreaming) stopStream()
    }
}
```

### 8. Fluxo de funcionamento

1. **App inicia** → solicita permissão de câmera se não tiver
2. **Surface fica pronta** → callback `surfaceChanged` dispara `startPreview()`
3. **Preview aparece na tela** → usuário seleciona preset (Desempenho/Equilibrado/Qualidade)
4. **Usuário toca FAB** → `startStream()` é chamado
   - `prepareVideo()` configura MediaCodec com resolução/FPS/bitrate
   - `prepareAudio()` desabilita áudio (MVP)
   - `startStream(path)` inicia servidor RTSP na porta 8554
5. **Overlay mostra URL** → `rtsp://192.168.X.Y:8554/live`
6. **Cliente conecta** (VLC, Oculi Client) → callback `onConnectionSuccess`
7. **Streaming ativo** → `onNewBitrate` atualiza stats periodicamente
8. **Usuário toca FAB** → `stopStream()` encerra

### 9. Testando o Android isoladamente

Antes de ir pro macOS, valide que o servidor funciona.

#### 9.1 VLC (GUI)

```
VLC → Mídia → Abrir Fluxo de Rede
URL: rtsp://192.168.X.Y:8554/live
→ Reproduzir
```

#### 9.2 ffplay com baixa latência

```bash
ffplay -fflags nobuffer -flags low_delay -framedrop \
       -rtsp_transport tcp \
       rtsp://192.168.X.Y:8554/live
```

#### 9.3 Inspecionar o stream

```bash
# Resolução, FPS, codec, bitrate reais
ffprobe rtsp://192.168.X.Y:8554/live

# Gravar em arquivo pra análise
ffmpeg -rtsp_transport tcp -i rtsp://192.168.X.Y:8554/live \
       -c copy output.mp4
```

#### 9.4 Medir latência

Abra o cronômetro do celular, aponte a câmera pra ele, abra stream no Mac, tire screenshot do Mac mostrando os dois cronômetros visíveis. A diferença é a latência total end-to-end.

### 10. Troubleshooting Android

| Sintoma | Causa provável | Solução |
|---------|---------------|---------|
| Preview preto | Permissão negada | Verificar Settings → Apps → OculiServer → Permissões |
| `ConnectChecker` não encontrado | Versão antiga RootEncoder | Usar `com.pedro.library` imports da v2.5+ |
| Stream abre e cai em 2s | Firewall/roteador bloqueando UDP | `-rtsp_transport tcp` no cliente |
| IP errado mostrado | VPN ativa (WireGuard) | Filtro de interfaces já incluído no código |
| Celular esquenta muito | Preset Qualidade em device médio | Trocar pra Equilibrado |
| Encoder falha ao iniciar | Resolução não suportada | Testar preset mais baixo primeiro |

---

## Parte 2 — macOS (Oculi Client)

### 11. Visão conceitual

No macOS moderno (13+), criar uma webcam virtual requer uma **Camera Extension** (System Extension) que se registra no **CoreMediaIO**. A arquitetura obrigatória tem dois processos:

- **Host App** (`.app`): UI, conecta RTSP, decodifica, envia frames
- **Camera Extension** (`.systemextension`): registra device virtual, recebe frames do host, entrega ao sistema

Eles comunicam via **IPC** (XPC ou CFMessagePort).

#### 11.1 Por que dois processos?

Apple isolou capabilities de sistema em processos separados por segurança. Extensions rodam em sandbox próprio, gerenciados pelo daemon `systemextensionsd`, com lifecycle independente do app host.

#### 11.2 Diagrama detalhado

```
┌──────────────────────────────────────────────────────────┐
│                   OculiClient.app (Host)                  │
│                                                           │
│  SwiftUI ──▶ RTSPClient ──▶ VideoDecoder                 │
│                │               │                          │
│                ▼               ▼                          │
│            FFmpegKit    VideoToolbox                      │
│                                │                          │
│                                ▼                          │
│                         CVPixelBuffer                     │
│                                │                          │
│                                ▼                          │
│                         IPC Producer ─────────────┐      │
└─────────────────────────────────────────────────┐ │      │
                                                   │ │      │
                              XPCConnection        │ │      │
                                                   │ │      │
┌─────────────────────────────────────────────────▼─▼────┐ │
│         OculiExtension.systemextension (Extension)     │ │
│                                                        │ │
│  IPC Consumer ──▶ CMSampleBuffer ──▶ CMIOExtensionStream│ │
│                                              │         │ │
└──────────────────────────────────────────────┼─────────┘ │
                                                │           │
                                                ▼           │
                                    CoreMediaIO registry    │
                                                │           │
                                                ▼           │
                        AVCaptureDevice "Oculi Cam" visível │
```

### 12. Setup do ambiente macOS

#### 12.1 Pré-requisitos

- macOS 13 Ventura ou superior (testado em macOS 15 Sequoia)
- Xcode 15 ou superior (App Store)
- Apple ID (grátis) ou Apple Developer Program ($99/ano)
- Conexão do celular Android na mesma rede

#### 12.2 Sobre assinatura de código

**Para desenvolvimento pessoal**:
- Sua Apple ID grátis permite assinar com "Personal Team"
- Limitação: System Extension requer approval manual toda vez que reinstalada
- Aprovação em: System Settings → Privacy & Security → botão "Allow"
- Pra distribuir pra outras máquinas: Apple Developer Program + notarização

**Para workaround durante dev (opcional)**:
- SIP desabilitado permite carregar extensions sem signing rigoroso
- Feito em Recovery Mode: `csrutil disable`
- **Não recomendado** — quebra outras proteções do sistema. Prefira signing local.

#### 12.3 Criação do projeto Xcode

```
Xcode → Create New Project → macOS → App
  Product Name: OculiClient
  Team: Personal Team (seu email)
  Organization Identifier: com.pleno
  Interface: SwiftUI
  Language: Swift
  Storage: None
  Include Tests: desmarcado
```

Salvar em `~/Projects/OculiClient`.

Verificar Hello World:
- Target no topo: "My Mac"
- `⌘R` para rodar
- Janela "Hello, world!" deve abrir

#### 12.4 Adicionando o target da Extension

Com o projeto aberto:

```
File → New → Target
Escolher template: macOS → Camera Extension
  Product Name: OculiExtension
  Team: Personal Team
  Bundle Identifier: com.pleno.OculiClient.OculiExtension
  Language: Swift
  Embed in Application: OculiClient
```

Xcode cria automaticamente:
- Target novo `OculiExtension`
- Arquivos template: `OculiExtensionProvider.swift`, `Info.plist`
- Embed da extension no host app via "Copy Files" phase

#### 12.5 Configuração de entitlements

**Host App entitlements** (`OculiClient.entitlements`):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<plist version="1.0">
<dict>
    <key>com.apple.security.app-sandbox</key>
    <true/>
    <key>com.apple.security.network.client</key>
    <true/>
    <key>com.apple.developer.system-extension.install</key>
    <true/>
</dict>
</plist>
```

**Extension entitlements** (`OculiExtension.entitlements`):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<plist version="1.0">
<dict>
    <key>com.apple.security.app-sandbox</key>
    <true/>
</dict>
</plist>
```

### 13. Dependências

#### 13.1 Adicionando FFmpegKit via Swift Package Manager

No Xcode:
```
File → Add Package Dependencies
URL: https://github.com/kewlbear/FFmpeg-iOS
(ou https://github.com/arthenica/ffmpeg-kit — versão mais completa)
Version: Up to Next Major
Add to target: OculiClient (apenas host, não na extension)
```

**Alternativa**: se FFmpegKit der conflitos, usar `libavformat` via Homebrew + bridging headers. Mais trabalho de setup, mas mais controle.

### 14. Estrutura de arquivos

```
OculiClient/
├── OculiClient/                          # Target Host App
│   ├── OculiClientApp.swift              # @main entry point
│   ├── ContentView.swift                 # UI principal
│   ├── Models/
│   │   ├── ConnectionState.swift
│   │   └── StreamSettings.swift
│   ├── Services/
│   │   ├── RTSPClient.swift              # Conexão RTSP via FFmpegKit
│   │   ├── VideoDecoder.swift            # Decode H.264 → CVPixelBuffer
│   │   └── ExtensionCommunicator.swift   # IPC com extension
│   ├── Views/
│   │   ├── PreviewView.swift             # Renderiza vídeo local
│   │   └── SettingsView.swift            # Config de URL, preset
│   └── OculiClient.entitlements
│
├── OculiExtension/                       # Target Extension
│   ├── OculiExtensionProvider.swift      # Provider principal
│   ├── OculiDeviceSource.swift           # CMIOExtensionDeviceSource
│   ├── OculiStreamSource.swift           # CMIOExtensionStreamSource
│   ├── IPCReceiver.swift                 # Recebe frames do host
│   ├── Info.plist
│   └── OculiExtension.entitlements
│
└── OculiClient.xcodeproj
```

### 15. Camera Extension — a peça central

#### 15.1 O que é `CMIOExtensionProvider`

É o "conector" entre sua extension e o sistema CMIO. Ele registra quais "devices" (câmeras) sua extension oferece. No nosso caso, oferece uma: "Oculi Cam".

#### 15.2 Arquivo `OculiExtensionProvider.swift`

```swift
import Foundation
import CoreMediaIO

class OculiExtensionProvider: CMIOExtensionProviderSource {

    private(set) var provider: CMIOExtensionProvider!
    private var deviceSource: OculiDeviceSource!

    init(clientQueue: DispatchQueue?) {
        provider = CMIOExtensionProvider(source: self, clientQueue: clientQueue)
        deviceSource = OculiDeviceSource(
            localizedName: "Oculi Cam"
        )

        do {
            try provider.addDevice(deviceSource.device)
        } catch {
            fatalError("Failed to add device: \(error)")
        }
    }

    func connect(to client: CMIOExtensionClient) throws {
        // Cliente (ex: Zoom) se conectando — pode liberar recursos aqui
    }

    func disconnect(from client: CMIOExtensionClient) {
        // Cliente desconectou
    }

    var availableProperties: Set<CMIOExtensionProperty> {
        return [.providerManufacturer]
    }

    func providerProperties(forProperties properties: Set<CMIOExtensionProperty>)
        throws -> CMIOExtensionProviderProperties
    {
        let providerProperties = CMIOExtensionProviderProperties(dictionary: [:])
        if properties.contains(.providerManufacturer) {
            providerProperties.manufacturer = "Pleno Inovação"
        }
        return providerProperties
    }

    func setProviderProperties(_ providerProperties: CMIOExtensionProviderProperties) throws {
        // Set properties se necessário
    }
}
```

#### 15.3 Arquivo `OculiDeviceSource.swift`

```swift
import Foundation
import CoreMediaIO
import CoreMedia

class OculiDeviceSource: NSObject, CMIOExtensionDeviceSource {

    private(set) var device: CMIOExtensionDevice!
    private var streamSource: OculiStreamSource!
    private let deviceID = UUID()

    init(localizedName: String) {
        super.init()

        let deviceID = UUID()
        self.device = CMIOExtensionDevice(
            localizedName: localizedName,
            deviceID: deviceID,
            legacyDeviceID: deviceID.uuidString,
            source: self
        )

        // Formato suportado: 1920x1080 @ 30fps, BGRA
        let dims = CMVideoDimensions(width: 1920, height: 1080)
        let format = CMFormatDescription.videoFormat(
            pixelFormat: kCVPixelFormatType_32BGRA,
            dimensions: dims
        )

        streamSource = OculiStreamSource(
            localizedName: "Oculi Stream",
            streamID: UUID(),
            streamFormat: CMIOExtensionStreamFormat(
                formatDescription: format,
                maxFrameDuration: CMTime(value: 1, timescale: 30),
                minFrameDuration: CMTime(value: 1, timescale: 30),
                validFrameDurations: nil
            ),
            device: device
        )

        do {
            try device.addStream(streamSource.stream)
        } catch {
            fatalError("Failed to add stream: \(error)")
        }
    }

    var availableProperties: Set<CMIOExtensionProperty> {
        return [.deviceTransportType, .deviceModel]
    }

    func deviceProperties(forProperties properties: Set<CMIOExtensionProperty>)
        throws -> CMIOExtensionDeviceProperties
    {
        let deviceProperties = CMIOExtensionDeviceProperties(dictionary: [:])
        if properties.contains(.deviceTransportType) {
            deviceProperties.transportType = kIOAudioDeviceTransportTypeVirtual
        }
        if properties.contains(.deviceModel) {
            deviceProperties.model = "Oculi Virtual Camera"
        }
        return deviceProperties
    }

    func setDeviceProperties(_ deviceProperties: CMIOExtensionDeviceProperties) throws {}
}

extension CMFormatDescription {
    static func videoFormat(
        pixelFormat: OSType,
        dimensions: CMVideoDimensions
    ) -> CMFormatDescription {
        var format: CMFormatDescription!
        CMVideoFormatDescriptionCreate(
            allocator: kCFAllocatorDefault,
            codecType: pixelFormat,
            width: dimensions.width,
            height: dimensions.height,
            extensions: nil,
            formatDescriptionOut: &format
        )
        return format
    }
}
```

#### 15.4 Arquivo `OculiStreamSource.swift`

```swift
import Foundation
import CoreMediaIO
import CoreMedia

class OculiStreamSource: NSObject, CMIOExtensionStreamSource {

    private(set) var stream: CMIOExtensionStream!
    private var _streamingCounter: UInt32 = 0
    private var _streamFormat: CMIOExtensionStreamFormat
    private var _timer: DispatchSourceTimer?
    private let _timerQueue = DispatchQueue(
        label: "com.pleno.oculi.stream.timer",
        qos: .userInteractive
    )

    // Buffer de frames mais recente recebido via IPC
    private var latestPixelBuffer: CVPixelBuffer?
    private let bufferLock = NSLock()

    init(
        localizedName: String,
        streamID: UUID,
        streamFormat: CMIOExtensionStreamFormat,
        device: CMIOExtensionDevice
    ) {
        self._streamFormat = streamFormat
        super.init()

        self.stream = CMIOExtensionStream(
            localizedName: localizedName,
            streamID: streamID,
            direction: .source,
            clockType: .hostTime,
            source: self
        )
    }

    var formats: [CMIOExtensionStreamFormat] {
        return [_streamFormat]
    }

    var activeFormatIndex: Int = 0

    var availableProperties: Set<CMIOExtensionProperty> {
        return [.streamActiveFormatIndex, .streamFrameDuration]
    }

    func streamProperties(forProperties properties: Set<CMIOExtensionProperty>)
        throws -> CMIOExtensionStreamProperties
    {
        let streamProperties = CMIOExtensionStreamProperties(dictionary: [:])
        if properties.contains(.streamActiveFormatIndex) {
            streamProperties.activeFormatIndex = 0
        }
        if properties.contains(.streamFrameDuration) {
            streamProperties.frameDuration = CMTime(value: 1, timescale: 30)
        }
        return streamProperties
    }

    func setStreamProperties(_ streamProperties: CMIOExtensionStreamProperties) throws {}

    func authorizedToStartStream(for client: CMIOExtensionClient) -> Bool {
        return true
    }

    // ─── Lifecycle do streaming ───────────────────────────────

    func startStream() throws {
        _streamingCounter += 1
        startFrameDelivery()
    }

    func stopStream() throws {
        if _streamingCounter > 1 {
            _streamingCounter -= 1
        } else {
            _streamingCounter = 0
            stopFrameDelivery()
        }
    }

    // ─── Entrega de frames ────────────────────────────────────

    private func startFrameDelivery() {
        _timer = DispatchSource.makeTimerSource(flags: .strict, queue: _timerQueue)
        _timer?.schedule(deadline: .now(), repeating: 1.0 / 30.0, leeway: .milliseconds(5))
        _timer?.setEventHandler { [weak self] in
            self?.sendFrame()
        }
        _timer?.resume()
    }

    private func stopFrameDelivery() {
        _timer?.cancel()
        _timer = nil
    }

    private func sendFrame() {
        bufferLock.lock()
        let buffer = latestPixelBuffer ?? generateTestFrame()
        bufferLock.unlock()

        var timing = CMSampleTimingInfo(
            duration: CMTime(value: 1, timescale: 30),
            presentationTimeStamp: CMClockGetTime(CMClockGetHostTimeClock()),
            decodeTimeStamp: .invalid
        )

        var formatDescription: CMFormatDescription?
        CMVideoFormatDescriptionCreateForImageBuffer(
            allocator: kCFAllocatorDefault,
            imageBuffer: buffer,
            formatDescriptionOut: &formatDescription
        )

        var sampleBuffer: CMSampleBuffer?
        CMSampleBufferCreateReadyWithImageBuffer(
            allocator: kCFAllocatorDefault,
            imageBuffer: buffer,
            formatDescription: formatDescription!,
            sampleTiming: &timing,
            sampleBufferOut: &sampleBuffer
        )

        if let sampleBuffer = sampleBuffer {
            stream.send(sampleBuffer, discontinuity: [], hostTimeInNanoseconds: 0)
        }
    }

    // Gera um frame de teste (barras coloridas) quando não há frame real
    private func generateTestFrame() -> CVPixelBuffer {
        let width = 1920
        let height = 1080
        var pixelBuffer: CVPixelBuffer?
        let attrs = [
            kCVPixelBufferCGImageCompatibilityKey: true,
            kCVPixelBufferCGBitmapContextCompatibilityKey: true
        ] as CFDictionary

        CVPixelBufferCreate(
            kCFAllocatorDefault,
            width, height,
            kCVPixelFormatType_32BGRA,
            attrs,
            &pixelBuffer
        )

        guard let buffer = pixelBuffer else { fatalError() }

        CVPixelBufferLockBaseAddress(buffer, [])
        let baseAddr = CVPixelBufferGetBaseAddress(buffer)
        let bytesPerRow = CVPixelBufferGetBytesPerRow(buffer)

        // Preenche com preto (por enquanto, só pra não crashar)
        memset(baseAddr, 0, bytesPerRow * height)

        CVPixelBufferUnlockBaseAddress(buffer, [])
        return buffer
    }

    // ─── API pública pra receber frames do host app via IPC ───

    func updateFrame(_ pixelBuffer: CVPixelBuffer) {
        bufferLock.lock()
        latestPixelBuffer = pixelBuffer
        bufferLock.unlock()
    }
}
```

### 16. Host App — RTSP client e decoder

#### 16.1 RTSPClient.swift (versão simplificada inicial)

```swift
import Foundation
import AVFoundation

class RTSPClient: ObservableObject {

    @Published var isConnected = false
    @Published var lastError: String?
    @Published var fps: Int = 0
    @Published var resolution: String = "—"

    private var rtspURL: URL?
    private var connectionTask: Task<Void, Never>?
    private var frameCounter = 0
    private var fpsTimer: Timer?

    // Callback que entrega frames decodificados pra quem precisar
    var onFrameDecoded: ((CVPixelBuffer) -> Void)?

    func connect(to urlString: String) {
        guard let url = URL(string: urlString) else {
            lastError = "URL inválida"
            return
        }

        self.rtspURL = url
        startFPSCounter()

        connectionTask = Task {
            await runConnection()
        }
    }

    func disconnect() {
        connectionTask?.cancel()
        stopFPSCounter()
        isConnected = false
    }

    private func runConnection() async {
        // TODO: Implementação real com FFmpegKit
        // Placeholder que simula conexão pra UI funcionar
        await MainActor.run {
            self.isConnected = true
            self.resolution = "1280x720"
        }

        // Loop de leitura de frames
        while !Task.isCancelled {
            // Aqui virá:
            // 1. av_read_frame do libav
            // 2. avcodec_send_packet / avcodec_receive_frame
            // 3. Conversão pra CVPixelBuffer via VideoToolbox
            // 4. Callback onFrameDecoded(pixelBuffer)

            frameCounter += 1
            try? await Task.sleep(nanoseconds: 33_000_000) // ~30fps
        }
    }

    private func startFPSCounter() {
        fpsTimer = Timer.scheduledTimer(withTimeInterval: 1.0, repeats: true) { _ in
            DispatchQueue.main.async {
                self.fps = self.frameCounter
                self.frameCounter = 0
            }
        }
    }

    private func stopFPSCounter() {
        fpsTimer?.invalidate()
        fpsTimer = nil
    }
}
```

**Nota**: implementação completa com FFmpegKit é extensa (~400 linhas) e depende de detalhes da versão da lib. Sprint 1A entrega o esqueleto com placeholder; Sprint 1B substitui o placeholder por decode real.

#### 16.2 ContentView.swift

```swift
import SwiftUI

struct ContentView: View {
    @StateObject private var rtspClient = RTSPClient()
    @State private var urlInput = "rtsp://192.168.1.100:8554/live"

    var body: some View {
        VStack(spacing: 20) {
            Text("Oculi Client")
                .font(.largeTitle)
                .fontWeight(.bold)

            GroupBox(label: Text("Conexão")) {
                VStack(alignment: .leading, spacing: 12) {
                    TextField("URL RTSP", text: $urlInput)
                        .textFieldStyle(.roundedBorder)
                        .disabled(rtspClient.isConnected)

                    HStack {
                        if rtspClient.isConnected {
                            Button("Desconectar") {
                                rtspClient.disconnect()
                            }
                            .buttonStyle(.borderedProminent)
                            .tint(.red)
                        } else {
                            Button("Conectar") {
                                rtspClient.connect(to: urlInput)
                            }
                            .buttonStyle(.borderedProminent)
                        }

                        Spacer()

                        Circle()
                            .fill(rtspClient.isConnected ? Color.green : Color.gray)
                            .frame(width: 12, height: 12)
                        Text(rtspClient.isConnected ? "Conectado" : "Desconectado")
                    }
                }
                .padding(8)
            }

            if rtspClient.isConnected {
                GroupBox(label: Text("Estatísticas")) {
                    VStack(alignment: .leading, spacing: 8) {
                        StatsRow(label: "Resolução", value: rtspClient.resolution)
                        StatsRow(label: "FPS", value: "\(rtspClient.fps)")
                        StatsRow(label: "Status", value: "Streaming")
                    }
                    .padding(8)
                }
            }

            if let error = rtspClient.lastError {
                Text("Erro: \(error)")
                    .foregroundColor(.red)
                    .font(.caption)
            }

            Spacer()
        }
        .padding()
        .frame(minWidth: 500, minHeight: 400)
    }
}

struct StatsRow: View {
    let label: String
    let value: String

    var body: some View {
        HStack {
            Text(label)
                .foregroundColor(.secondary)
            Spacer()
            Text(value)
                .fontWeight(.medium)
                .monospacedDigit()
        }
    }
}
```

#### 16.3 OculiClientApp.swift

```swift
import SwiftUI

@main
struct OculiClientApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()
                .frame(minWidth: 500, minHeight: 400)
        }
        .windowResizability(.contentSize)
    }
}
```

### 17. Instalação e aprovação da Camera Extension

#### 17.1 Código pra instalar a extension a partir do host app

```swift
import SystemExtensions

class ExtensionManager: NSObject, OSSystemExtensionRequestDelegate {

    static let shared = ExtensionManager()

    private let extensionBundleID = "com.pleno.OculiClient.OculiExtension"

    func installExtension() {
        let request = OSSystemExtensionRequest.activationRequest(
            forExtensionWithIdentifier: extensionBundleID,
            queue: .main
        )
        request.delegate = self
        OSSystemExtensionManager.shared.submitRequest(request)
    }

    func request(
        _ request: OSSystemExtensionRequest,
        actionForReplacingExtension existing: OSSystemExtensionProperties,
        withExtension ext: OSSystemExtensionProperties
    ) -> OSSystemExtensionRequest.ReplacementAction {
        return .replace
    }

    func requestNeedsUserApproval(_ request: OSSystemExtensionRequest) {
        print("Aguardando aprovação do usuário em System Settings → Privacy & Security")
    }

    func request(
        _ request: OSSystemExtensionRequest,
        didFinishWithResult result: OSSystemExtensionRequest.Result
    ) {
        print("Extension instalada: \(result)")
    }

    func request(_ request: OSSystemExtensionRequest, didFailWithError error: Error) {
        print("Falha ao instalar: \(error)")
    }
}
```

#### 17.2 Fluxo de aprovação

1. Primeira execução do app → chama `ExtensionManager.shared.installExtension()`
2. Sistema pede aprovação → abre System Settings automaticamente
3. Usuário clica "Allow" em Privacy & Security → Security
4. Extension ativa → "Oculi Cam" aparece em dispositivos do sistema
5. Próximas execuções → extension já instalada, sem nova aprovação

### 18. Comunicação IPC host ↔ extension

#### 18.1 Arquitetura XPC

```
Host App                         Extension
────────                         ─────────
NSXPCConnection                  NSXPCListener
    │                                 │
    │ sendFrame(CVPixelBuffer) ──────▶│
    │                                 │ ▼
    │                           updateFrame(buffer)
    │                                 │ ▼
    │                           CMSampleBuffer
    │                                 │ ▼
    │                           stream.send(...)
```

#### 18.2 Protocol compartilhado

```swift
// FrameProtocol.swift — compartilhado entre ambos targets
import Foundation
import CoreVideo

@objc protocol FrameReceiverProtocol {
    func receiveFrame(_ pixelBufferData: Data, width: Int, height: Int)
}
```

Implementação detalhada do XPC fica para Sprint 3 — requer configuração de Machservice name, listeners em ambos os lados e serialização de `CVPixelBuffer`.

### 19. Fluxo completo end-to-end

```
1. Usuário abre OculiClient.app
2. Primeira vez: app pede instalação da Camera Extension
   → Sistema abre Settings → usuário aprova
   → Extension ativa, "Oculi Cam" disponível
3. App mostra UI com campo pra URL RTSP
4. Usuário cola rtsp://192.168.X.Y:8554/live (do Android)
5. Clica "Conectar"
6. RTSPClient abre conexão via FFmpegKit
7. Stream começa a chegar em H.264
8. VideoToolbox decoda → CVPixelBuffer
9. Host envia buffer via XPC pra extension
10. Extension entrega CMSampleBuffer ao CMIO
11. Usuário abre Zoom → seleciona "Oculi Cam"
12. Zoom usa o feed do celular como webcam
```

### 20. Troubleshooting macOS

| Sintoma | Causa provável | Solução |
|---------|---------------|---------|
| Extension não instala | Signing inválido | Verificar Personal Team + entitlements |
| "Oculi Cam" não aparece | Aprovação pendente | System Settings → Privacy → Security |
| Zoom crasha ao selecionar | Formato incompatível | Validar BGRA + resolução suportada |
| Nenhum frame chega | IPC quebrada | Logs do extension em Console.app |
| FFmpegKit não linka | Arquitetura errada | Validar arm64 vs x86_64 |
| App fica "Indexing" eterno | DerivedData corrompido | `rm -rf ~/Library/Developer/Xcode/DerivedData` |

---

## 5. Integração e testes end-to-end

### 21. Checklist de validação progressiva

**Nível 1 — Android isolado**:
- [ ] App compila e roda
- [ ] Preview da câmera aparece na tela
- [ ] FAB inicia streaming sem erro
- [ ] URL RTSP aparece no overlay
- [ ] VLC no Mac consegue conectar e ver vídeo
- [ ] ffprobe mostra resolução/FPS esperados dos presets

**Nível 2 — Oculi Client sem extension**:
- [ ] Xcode project compila
- [ ] Hello World abre janela
- [ ] UI de conexão renderiza
- [ ] Conectar ao RTSP do Android não crasha
- [ ] Stats mostram FPS > 0

**Nível 3 — Extension instalada**:
- [ ] Extension aparece em Settings → Privacy & Security
- [ ] Aprovação bem-sucedida
- [ ] "Oculi Cam" visível em Photo Booth (mostra frame de teste)
- [ ] Photo Booth não crasha selecionando Oculi Cam

**Nível 4 — Integração completa**:
- [ ] Frames do Android chegam via IPC na extension
- [ ] Photo Booth mostra vídeo real do celular
- [ ] Zoom mostra vídeo real do celular
- [ ] Google Meet (Chrome) mostra vídeo real
- [ ] Latência total ≤ 500ms

### 22. Medição de latência end-to-end

```
1. Celular mostra cronômetro em execução
2. Aponte câmera pro cronômetro (feedback visual)
3. Abra Photo Booth no Mac mostrando Oculi Cam
4. Screenshot simultâneo mostrando ambos
5. Diferença = latência total Android→macOS
```

Meta: ≤ 300ms em LAN com preset Equilibrado.

---

## 6. Roadmap de evolução

### Fase 1 — MVP (objetivo atual)
- Android server + macOS client + extension básica
- Um preset (Balanced), câmera traseira, H.264
- Latência aceitável em LAN

### Fase 2 — Controles
- Toggle câmera frontal/traseira no Android
- 3 presets selecionáveis no Mac
- Lock AE/AWB/AF pra consistência
- Reconexão automática

### Fase 3 — Performance
- Transporte via USB (adb reverse) como opção
- HEVC (H.265) como opção
- WebRTC como protocolo alternativo

### Fase 4 — IA on-device
- CameraX ImageAnalysis em paralelo ao encoder
- TensorFlow Lite pra modelos embarcados
- Features: background blur, auto-framing, face tracking

### Fase 5 — Distribuição
- Apple Developer Program ($99/ano)
- Notarização e DMG installer
- Auto-update
- Landing page e positioning comercial

---

## 7. Referências técnicas

### Android
- CameraX: https://developer.android.com/training/camerax
- MediaCodec: https://developer.android.com/reference/android/media/MediaCodec
- RootEncoder: https://github.com/pedroSG94/RootEncoder
- RTSP RFC: https://datatracker.ietf.org/doc/html/rfc7826

### macOS
- CoreMediaIO Extensions: https://developer.apple.com/documentation/coremediaio/creating_a_camera_extension_with_core_media_i_o
- System Extensions: https://developer.apple.com/documentation/systemextensions
- VideoToolbox: https://developer.apple.com/documentation/videotoolbox
- FFmpegKit: https://github.com/arthenica/ffmpeg-kit
- Sample code Apple: https://developer.apple.com/documentation/coremediaio/creating_a_camera_extension_with_core_media_i_o

### RTSP / H.264
- H.264 spec: ITU-T H.264
- RTP Payload for H.264: RFC 6184
- FFmpeg docs: https://ffmpeg.org/documentation.html

---

## Apêndice A — Glossário

| Termo | Significado |
|-------|------------|
| **CMIO** | CoreMediaIO, framework de dispositivos de mídia no macOS |
| **CMSampleBuffer** | Container de frame de vídeo/áudio no macOS |
| **CVPixelBuffer** | Representação de imagem em memória (Core Video) |
| **Entitlement** | Permissão declarada que o app pode usar |
| **GOP** | Group of Pictures, intervalo entre keyframes |
| **H.264** | Codec de vídeo AVC, padrão universal |
| **ISP** | Image Signal Processor, chip que processa imagem do sensor |
| **NAL** | Network Abstraction Layer, unidade do H.264 |
| **RTP** | Real-time Transport Protocol, carrega o vídeo |
| **RTSP** | Real-Time Streaming Protocol, controla a sessão |
| **SDP** | Session Description Protocol, metadata do stream |
| **System Extension** | Processo privilegiado gerenciado pelo macOS |
| **VideoToolbox** | Framework Apple pra encode/decode de vídeo |
| **XPC** | Inter-process communication no macOS |
| **YUV** | Espaço de cor com luminância + cromância |

---

## Apêndice B — Comandos úteis

### Android (adb)
```bash
adb devices                          # listar devices conectados
adb logcat -s OculiServer            # logs do app
adb forward tcp:8554 tcp:8554        # USB em vez de WiFi (host→device)
adb reverse tcp:8554 tcp:8554        # USB reverse (device→host)
```

### macOS (desenvolvimento)
```bash
# Listar extensions instaladas
systemextensionsctl list

# Reset de extensions durante dev
systemextensionsctl reset

# Logs da extension em tempo real
log stream --predicate 'subsystem == "com.pleno.OculiExtension"'

# Limpar DerivedData
rm -rf ~/Library/Developer/Xcode/DerivedData
```

### Debugging de stream
```bash
# Inspecionar stream RTSP
ffprobe rtsp://192.168.X.Y:8554/live

# Player com baixa latência
ffplay -fflags nobuffer -flags low_delay -framedrop \
       -rtsp_transport tcp rtsp://192.168.X.Y:8554/live

# Gravar stream
ffmpeg -rtsp_transport tcp -i rtsp://192.168.X.Y:8554/live \
       -c copy output.mp4

# Verificar codec/bitrate real
ffmpeg -i rtsp://192.168.X.Y:8554/live -t 5 -f null -
```

---

*Documento vivo — atualizar conforme o projeto evolui.*

*Versão 1.0 — Projeto Oculi — Pleno Inovação LTDA*
