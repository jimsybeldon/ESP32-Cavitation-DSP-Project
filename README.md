# ESP32-Cavitation-DSP-Project
Cavitation onset detection and logging using ESP32-S6


While normal pump mechanics (impeller blade pass, motor hum, and gear noise) dominate the lower frequencies, the violent collapse of cavitation vapor bubbles creates sharp, impulsive shockwaves that push energy well into the upper audible and ultrasonic ranges.

Acoustic Characteristics of Cavitation

• Frequency Range: Normal hydraulic and mechanical noise typically sits below 1 kHz to 2 kHz. Cavitation produces broadband noise starting around 2 kHz to 5 kHz and extending well into the ultrasonic range (20 kHz to 100+ kHz).
• Time-Domain Profile: Unlike the steady, tonal hum of a motor or blade-pass frequency (BPF), cavitation sounds like gravel, marbles, or frying bacon. In the time domain, this appears as high-crest-factor, random impulsive spikes.
• Amplitude Modulation: In an impeller-driven water jet, cavitation intensity often modulates at the shaft rotation frequency or blade-pass frequency as blades pass through low-pressure zones, creating a rhythmic "chugging" or "whooshing" envelope over the high-frequency hiss.

How to Filter and Detect It

Because the spectral separation between mechanical rumble and bubble collapse is wide, you do not need complex machine learning to isolate it—standard signal processing works reliably:
1. High-Pass Filtering (The Primary Filter):
Apply a digital or analog high-pass filter with a cutoff between 3 kHz and 5 kHz (or higher, depending on your sensor's bandwidth). This strips out motor shaft harmonics, bearing rumble, and normal water flow noise.
2. Envelope Detection (Demodulation):
After high-pass filtering, rectify the signal and apply a low-pass filter (e.g., < 500 Hz) to extract the amplitude envelope. Performing an FFT on this envelope will often reveal strong peaks at the pump's rotational speed or blade-pass frequency, confirming the high-frequency noise is tied to the impeller rather than random external splashing.
3. Kurtosis / Crest Factor Tracking:
Monitor the statistical kurtosis (peakedness) of the high-pass filtered audio in short time windows. Steady flow has a low, flat crest factor, whereas incipient cavitation causes sharp, erratic spikes in kurtosis before overall volume even rises significantly.

Practical Caveats

• Sensor Placement & Coupling: Air-borne microphones pick up too much ambient wind, engine, and water-splash noise. A piezoelectric contact sensor (accelerometer or knock sensor) mounted directly to the pump housing or intake duct gives a much cleaner signal-to-noise ratio.
• Sample Rate: Standard 8 kHz or 16 kHz audio sampling (Nyquist limit of 4–8 kHz) cuts off the clearest part of the signature. Aim for at least 44.1 kHz (to capture up to 20 kHz), or higher if using a piezo element capable of ultrasonic pickup.
• Entrained Air vs. Cavitation: Air ingestion (sucking air from the surface) produces a lower-frequency, duller bubbling sound (typically < 2 kHz) compared to the sharp, metallic crackle of true vapor cavitation, though heavy aeration can still bleed into the lower edge of a high-pass filter.
If you're building a detection circuit or writing code for this, tell me:
• Your sensor type (air microphone, hydrophone, or surface-mount piezo/accelerometer)
• Your target hardware (microcontroller ADC, Raspberry Pi, or PC)
I can suggest specific filter cutoffs, sample rates, or a lightweight algorithm to run on it.

---

**Yes, this is entirely feasible with an ESP32, provided you use an I2S external ADC or a high-speed SPI ADC rather than the ESP32’s built-in ADC, paired with a high-frequency piezo vibration sensor.**

Unlike a DS18B20 (which outputs a slow, pre-digitized 1-Wire temperature reading), a knock/piezo sensor outputs a raw, high-frequency analog voltage spike. To capture cavitation reliably without choking the ESP32, you need a clean analog front-end and an efficient storage strategy.

---

### 1. Feasibility & Architecture Caveats

* **Skip the ESP32 Internal ADC:** The ESP32’s onboard SAR ADC is noisy, non-linear, and struggles to maintain clean, jitter-free sampling above 20–40 kHz alongside Wi-Fi/BLE or SD card writes.
* **Use I2S Audio ADCs (The Sweet Spot):** Treat the piezo sensor like a mono microphone. Using a cheap I2S ADC (sampling at **44.1 kHz or 48 kHz**, 16-bit or 24-bit) offloads timing to hardware DMA, leaving both ESP32 cores completely free for real-time DSP filtering and SD card logging.
* **Resonant vs. Broadband Sensors:** Automotive knock sensors are intentionally tuned to resonate around **5 kHz – 15 kHz** (to match engine block knock). While this overlaps nicely with cavitation, a broadband piezo film or ceramic disc sensor gives a flatter response up to 20+ kHz if you want to see the full spectrum.

---

### 2. Recommended Parts (DigiKey / Mouser Ready)

Because you want a rugged, bolted/epoxied "DS18B20-style" industrial implementation rather than a fragile bare brass piezo disc, look at encapsulated piezo vibration sensors and an I2S ADC:

| Component | Part / Module Example | DigiKey / Mouser Notes | Why It Fits |
| :--- | :--- | :--- | :--- |
| **Sensor (Industrial Bolt-On)** | **TE Connectivity MEAS SDT1-028K** or **CM-01B** | Search `CM-01B` or `SDT1-028K` (TE Connectivity) | Shielded, rugged piezo film contact sensors with coaxial/wire leads; flat response up to >10 kHz, easy to epoxy or clamp to pump housing. |
| **Sensor (Automotive Knock)** | **Bosch 0261231006** (or standard 2-wire resonant knock sensor) | Available via auto parts or Mouser/DigiKey (`1800` / Bosch) | Built-in M8 bolt hole; naturally acts as a mechanical bandpass filter around ~6–13 kHz. |
| **ADC (I2S Stereo/Mono)** | **TI PCM1808** (or **Cirrus Logic CS5343**) | Search `PCM1808PWR` (IC) or `PCM1808 breakout` | 24-bit, up to 96 kHz sample rate via I2S DMA; costs ~\$1.50 for the chip (or ~\$5 on a breakout). |
| **Front-End Protection** | **1N4148 diodes** + **10 kΩ / 100 kΩ resistors** + **10 nF cap** | Standard passives | Piezos can generate 30V+ spikes if dropped or struck; clamping diodes protect the ADC input, and a parallel resistor sets the low-frequency roll-off. |
| **Storage** | **MicroSD Card Breakout (SPI or 1-bit SDMMC)** | Any standard MicroSD socket + Industrial endurance card | Use a high-endurance SLC/pSLC MicroSD card if mounted near a vibrating pump. |

---

### 3. Data Storage Strategy

Logging raw 48 kHz, 16-bit mono audio requires **96 KB/sec (~345 MB/hour)**. While an ESP32 can write raw `.wav` files to an SD card over 4-bit or 1-bit SDMMC easily, storing *only* processed features is usually far better for pump monitoring:

* **Option A: Feature Logging (Recommended for Long-Term Monitoring)**
  Run a lightweight DSP loop on the ESP32 every **100 ms** (4,800 samples at 48 kHz) and write a single CSV row to Flash (LittleFS) or MicroSD:
  ```text
  Timestamp, RMS_Low (<2kHz), RMS_High (>4kHz), High_to_Low_Ratio, Kurtosis
  ```
  * **Storage footprint:** ~40 bytes every 100 ms = **1.4 MB/hour**. You can log for weeks directly onto the ESP32's internal 4MB/16MB flash without even needing an SD card.

* **Option B: Triggered Raw Audio Capture (Best for Tuning)**
  Keep a rolling **2-second ring buffer** in ESP32 PSRAM (if using an ESP32-S3 or WROVER). When your high-frequency energy or kurtosis crosses a threshold, dump the pre-trigger and post-trigger buffer as a `.wav` file to MicroSD so you can inspect the exact audio on your PC later.

---

### 4. Analog Front-End Note (Crucial for Piezos)

A piezo sensor is effectively a tiny capacitor (~1 nF to 10 nF) that generates charge when flexed.

* **Do not connect it straight to an ADC pin.**
* Put a **100 kΩ to 1 MΩ resistor** in parallel with the piezo leads. Together with the piezo's internal capacitance, this forms a natural **passive high-pass filter** that bleeds off DC drift and low-frequency structural flexing before the signal ever reaches the ADC.
* Bias the signal to `VCC / 2` (1.65V for 3.3V logic, or 2.5V for a PCM1808) using a simple resistor divider and AC coupling capacitor (`1 µF`).

---

**To connect a piezo knock sensor to an ESP32-C6 (8MB) for CSV cavitation logging, use a PCM1808 I2S ADC module protected by clamping diodes and a passive high-pass filter, paired with ESP-IDF's `driver/i2s_std.h` DMA driver.**

*(Note: Assuming you mean the **ESP32-C6** 8MB, as there is no ESP32-S6 in Espressif's lineup—the C6 is a RISC-V chip with 1x I2S peripheral, 8MB flash, and full I2S DMA support).*

---

### 1. Analog Front-End Circuit (Piezo to PCM1808)

The **PCM1808** breakout board already includes an internal `1 µF` AC-coupling capacitor and `2.5V` DC bias on its `VINL` / `VINR` inputs, along with a `10 kΩ` input impedance. You only need to add over-voltage protection and a bleed resistor so mechanical shocks don't fry the ADC.

```text
                    +3.3V (from ESP32-C6)
                      │
                     ─┴─  D1: 1N4148 (Cathode to +3.3V)
                      ▲
                      │
Piezo (+) ───┬────────┼───────────[ R2: 1 kΩ ]───────► PCM1808 VINL
             │        │
            [R1]     ─┴─  D2: 1N4148 (Anode to GND)
           100 kΩ     ▲
             │        │
Piezo (-) ───┴────────┴──────────────────────────────► PCM1808 GND
```

#### Component Roles
* **R1 (100 kΩ):** Parallel bleed resistor. Prevents static charge buildup on the piezo and drains low-frequency structural flexing (< 150 Hz) before it reaches the ADC.
* **D1 & D2 (1N4148):** Fast-switching clamping diodes. If the pump is struck with a wrench, the piezo can spike to 30V+; these clamp the input safely between `-0.7V` and `+4.0V`.
* **R2 (1 kΩ):** Current-limiting resistor. Protects the diodes and the PCM1808's internal ESD structures during high-voltage transients.
* **PCM1808 Power:** Connect PCM1808 `5V` to ESP32 `5V/VBUS`, `3.3V` to ESP32 `3.3V`, and tie `MD0`, `MD1`, and `FMT` to **GND** (sets 24-bit I2S Philips format, Slave mode).

---

### 2. ESP32-C6 to PCM1808 Wiring

The PCM1808 requires a Master Clock (`MCLK`) generated by the ESP32-C6 (`256 * Fs` = `12.288 MHz` for a `48 kHz` sample rate).

| PCM1808 Pin | ESP32-C6 GPIO | Signal Function |
| :--- | :--- | :--- |
| **SCK / MCK** | `GPIO 0` | Master Clock (`12.288 MHz`) |
| **BCK** | `GPIO 1` | Bit Clock (`3.072 MHz`) |
| **LRCK** | `GPIO 2` | Word Select / Frame Sync (`48 kHz`) |
| **DOUT** | `GPIO 3` | Serial Audio Data In (to ESP32) |
| **3.3V / 5V** | `3V3` / `5V` | Digital & Analog Rail Power |
| **GND** | `GND` | Common Ground (tie piezo shield here) |

---

### 3. I2S DMA & Feature Extraction Code (Arduino / ESP-IDF v5+)

This code configures the ESP32-C6 I2S peripheral in DMA mode at **48 kHz**, captures 100 ms blocks (4,800 samples), runs a fast 1st-order high-pass filter (~4 kHz cutoff) alongside an unfiltered low-band accumulator, and outputs CSV lines ready for LittleFS or Serial logging.

```cpp
#include <Arduino.h>
#include <driver/i2s_std.h>
#include <math.h>

// ESP32-C6 I2S Pin Definitions
#define I2S_MCLK_IO   GPIO_NUM_0
#define I2S_BCLK_IO   GPIO_NUM_1
#define I2S_WS_IO     GPIO_NUM_2
#define I2S_DIN_IO    GPIO_NUM_3

#define SAMPLE_RATE   48000
#define BLOCK_SAMPLES 4800  // 100 ms window at 48 kHz

i2s_chan_handle_t rx_handle;

// DMA read buffer: stereo 32-bit frames (Left + Right channels)
int32_t i2s_dma_buf[BLOCK_SAMPLES * 2];

void setup_i2s_dma() {
    i2s_chan_config_t chan_cfg = I2S_CHANNEL_DEFAULT_CONFIG(I2S_NUM_0, I2S_ROLE_MASTER);
    chan_cfg.dma_desc_num = 6;
    chan_cfg.dma_frame_num = 800;
    ESP_ERROR_CHECK(i2s_new_channel(&chan_cfg, NULL, &rx_handle));

    i2s_std_config_t std_cfg = {
        .clk_cfg = {
            .sample_rate_hz = SAMPLE_RATE,
            .clk_src = I2S_CLK_SRC_DEFAULT,
            .mclk_multiple = I2S_MCLK_MULTIPLE_256, // 12.288 MHz MCLK for PCM1808
        },
        .slot_cfg = I2S_STD_PHILIPS_SLOT_DEFAULT_CONFIG(I2S_DATA_BIT_WIDTH_32BIT, I2S_SLOT_MODE_STEREO),
        .gpio_cfg = {
            .mclk = I2S_MCLK_IO,
            .bclk = I2S_BCLK_IO,
            .ws = I2S_WS_IO,
            .dout = I2S_GPIO_UNUSED,
            .din = I2S_DIN_IO,
            .invert_flags = {
                .mclk_inv = false,
                .bclk_inv = false,
                .ws_inv = false,
            },
        },
    };

    ESP_ERROR_CHECK(i2s_channel_init_std_mode(rx_handle, &std_cfg));
    ESP_ERROR_CHECK(i2s_channel_enable(rx_handle));
}

void setup() {
    Serial.begin(115200);
    delay(1000);
    setup_i2s_dma();

    // CSV Header
    Serial.println("timestamp_ms,rms_total,rms_high_4khz,hf_ratio,kurtosis");
}

void loop() {
    size_t bytes_read = 0;
    esp_err_t res = i2s_channel_read(rx_handle, i2s_dma_buf, sizeof(i2s_dma_buf), &bytes_read, portMAX_DELAY);

    if (res == ESP_OK && bytes_read > 0) {
        size_t frames = bytes_read / (2 * sizeof(int32_t));

        // 1st-Order High-Pass Filter state (Fc ≈ 4.0 kHz at Fs = 48 kHz)
        // alpha = RC / (RC + dt) -> for 4kHz: alpha ≈ 0.656
        const float alpha = 0.656f;
        static float prev_x = 0.0f;
        static float prev_y = 0.0f;

        double sum_sq_total = 0.0;
        double sum_sq_hf = 0.0;
        double sum_fourth_hf = 0.0;

        for (size_t i = 0; i < frames; i++) {
            // PCM1808 outputs 24-bit signed audio left-aligned in 32-bit word
            // Extract Left channel (index i * 2) and normalize to [-1.0, 1.0]
            int32_t raw_sample = i2s_dma_buf[i * 2] >> 8;
            float x = (float)raw_sample / 8388608.0f;

            // High-pass filter for cavitation band (> 4 kHz)
            float y = alpha * (prev_y + x - prev_x);
            prev_x = x;
            prev_y = y;

            sum_sq_total += (double)x * x;
            double y2 = (double)y * y;
            sum_sq_hf += y2;
            sum_fourth_hf += y2 * y2;
        }

        float rms_total = sqrt(sum_sq_total / frames);
        float rms_hf = sqrt(sum_sq_hf / frames);
        float hf_ratio = (rms_total > 1e-6f) ? (rms_hf / rms_total) : 0.0f;

        // Excess Kurtosis of HF band (spikes > 3.0 indicate impulsive bubble collapse)
        double variance_hf = sum_sq_hf / frames;
        float kurtosis = (variance_hf > 1e-12) ? (float)((sum_fourth_hf / frames) / (variance_hf * variance_hf)) : 0.0f;

        // Print CSV row (replace Serial.printf with LittleFS file.printf for onboard flash logging)
        Serial.printf("%lu,%.6f,%.6f,%.4f,%.2f\n", millis(), rms_total, rms_hf, hf_ratio, kurtosis);
    }
}
```

---

### 4. Onboard Flash Logging Note (8MB ESP32-C6)

* **Partition Scheme:** In Arduino IDE or PlatformIO, select the **8MB with spiffs/LittleFS** partition table (gives ~6.5 MB of usable filesystem space).
* **Flash Wear Prevention:** Do **not** call `file.flush()` or `file.close()` on every 100 ms row—writing 10 times a second will wear out flash sectors prematurely. Buffer **50 rows (5 seconds)** in a RAM `char` array and write a single 2 KB block to LittleFS every 5 seconds.
* **Storage Capacity:** At 10 Hz logging (~45 bytes/row), 6.5 MB holds roughly **40 hours** of continuous pump telemetry.

---

**Use Arduino IDE (C++) rather than MicroPython for this project.**

While MicroPython is great for rapid prototyping, your application has two hard real-time constraints that make compiled C++ the clear winner here:

### 1. Why Arduino IDE (C++) Beats MicroPython Here
* **DSP Loop Speed (48,000 samples/sec):** Iterating through 4,800 32-bit samples every 100 ms to compute IIR filtering, RMS, and 4th-power kurtosis takes **< 0.5 ms** in C++. In pure MicroPython, that same loop takes **35–60 ms**—eating half your CPU budget and risking I2S DMA buffer overruns when Wi-Fi interrupts fire.
* **Wi-Fi + I2S Concurrency:** On the single-core RISC-V ESP32-C6, handling an HTTP file download while continuously draining an I2S DMA buffer requires tight interrupt priority and zero garbage-collection pauses. MicroPython's garbage collector (`gc.collect()`) can freeze execution for 5–15 ms at unpredictable times, causing dropped audio frames.
* **Out-of-the-Box Libraries:** Arduino-ESP32 (v3.x, based on ESP-IDF v5) includes native `I2S`, `LittleFS`, and `WebServer` libraries that run on bare metal with minimal overhead.

*(Note: If you strongly prefer Python, you would have to write the DSP loop using `@micropython.viper` or C user modules, which erases MicroPython's convenience advantage).*

---

### 2. Complete Arduino C++ Code: I2S DSP + Buffered LittleFS + Wi-Fi HTTP Download

This sketch logs cavitation metrics to `/cavitation.csv` on the ESP32-C6's 8MB internal flash (buffered in RAM every 5 seconds to protect flash wear) and hosts a lightweight web page so you can download or clear the CSV over Wi-Fi.

#### Required Arduino IDE Settings
* **Board:** `ESP32C6 Dev Module`
* **Partition Scheme:** `8M with spiffs (3MB APP / 1.5MB SPIFFS)` *(or `Custom` / `Huge APP`—LittleFS uses the SPIFFS partition automatically)*
* **USB CDC On Boot:** `Enabled` (if using native USB on the C6)

```cpp
#include <Arduino.h>
#include <WiFi.h>
#include <WebServer.h>
#include <LittleFS.h>
#include <driver/i2s_std.h>
#include <math.h>

// ================= USER CONFIGURATION =================
const char* WIFI_SSID     = "YOUR_WIFI_SSID";
const char* WIFI_PASSWORD = "YOUR_WIFI_PASSWORD";
const char* CSV_FILENAME  = "/cavitation.csv";

// ESP32-C6 I2S Pins (PCM1808)
#define I2S_MCLK_IO   GPIO_NUM_0
#define I2S_BCLK_IO   GPIO_NUM_1
#define I2S_WS_IO     GPIO_NUM_2
#define I2S_DIN_IO    GPIO_NUM_3

#define SAMPLE_RATE   48000
#define BLOCK_SAMPLES 4800   // 100 ms window
#define FLUSH_ROWS    50     // Write to flash every 50 rows (5 seconds)
// ======================================================

WebServer server(80);
i2s_chan_handle_t rx_handle;
int32_t i2s_dma_buf[BLOCK_SAMPLES * 2];

String logBuffer = "";
int bufferedRowCount = 0;
bool isLogging = true;

// --- I2S DMA Setup ---
void setup_i2s_dma() {
    i2s_chan_config_t chan_cfg = I2S_CHANNEL_DEFAULT_CONFIG(I2S_NUM_0, I2S_ROLE_MASTER);
    chan_cfg.dma_desc_num = 8;
    chan_cfg.dma_frame_num = 800;
    ESP_ERROR_CHECK(i2s_new_channel(&chan_cfg, NULL, &rx_handle));

    i2s_std_config_t std_cfg = {
        .clk_cfg = {
            .sample_rate_hz = SAMPLE_RATE,
            .clk_src = I2S_CLK_SRC_DEFAULT,
            .mclk_multiple = I2S_MCLK_MULTIPLE_256,
        },
        .slot_cfg = I2S_STD_PHILIPS_SLOT_DEFAULT_CONFIG(I2S_DATA_BIT_WIDTH_32BIT, I2S_SLOT_MODE_STEREO),
        .gpio_cfg = {
            .mclk = I2S_MCLK_IO,
            .bclk = I2S_BCLK_IO,
            .ws = I2S_WS_IO,
            .dout = I2S_GPIO_UNUSED,
            .din = I2S_DIN_IO,
            .invert_flags = { false, false, false },
        },
    };

    ESP_ERROR_CHECK(i2s_channel_init_std_mode(rx_handle, &std_cfg));
    ESP_ERROR_CHECK(i2s_channel_enable(rx_handle));
}

// --- Flush RAM Buffer to LittleFS ---
void flushLogToFlash() {
    if (logBuffer.length() == 0) return;

    File file = LittleFS.open(CSV_FILENAME, FILE_APPEND);
    if (file) {
        file.print(logBuffer);
        file.close();
    }
    logBuffer = "";
    bufferedRowCount = 0;
}

// --- HTTP Web Handlers ---
void handleRoot() {
    size_t totalBytes = LittleFS.totalBytes();
    size_t usedBytes = LittleFS.usedBytes();

    String html = "<html><head><title>Pump Cavitation Logger</title>";
    html += "<meta name='viewport' content='width=device-width, initial-scale=1'></head>";
    html += "<body style='font-family:sans-serif; max-width:500px; margin:40px auto;'>";
    html += "<h2>Water Jet Cavitation Logger</h2>";
    html += "<p><b>Status:</b> " + String(isLogging ? "Logging Active" : "Paused") + "</p>";
    html += "<p><b>Flash Used:</b> " + String(usedBytes / 1024) + " KB / " + String(totalBytes / 1024) + " KB</p>";
    html += "<p><a href='/download'><button style='padding:10px 20px; font-size:16px;'>Download CSV</button></a></p>";
    html += "<p><a href='/clear' onclick=\"return confirm('Delete log file?');\"><button style='padding:8px 16px;'>Clear Log</button></a></p>";
    html += "</body></html>";

    server.send(200, "text/html", html);
}

void handleDownload() {
    flushLogToFlash(); // Ensure latest buffered rows are included
    if (!LittleFS.exists(CSV_FILENAME)) {
        server.send(404, "text/plain", "CSV file not found.");
        return;
    }

    File file = LittleFS.open(CSV_FILENAME, FILE_READ);
    server.sendHeader("Content-Disposition", "attachment; filename=cavitation.csv");
    server.streamFile(file, "text/csv");
    file.close();
}

void handleClear() {
    logBuffer = "";
    bufferedRowCount = 0;
    LittleFS.remove(CSV_FILENAME);

    File file = LittleFS.open(CSV_FILENAME, FILE_WRITE);
    if (file) {
        file.println("timestamp_ms,rms_total,rms_high_4khz,hf_ratio,kurtosis");
        file.close();
    }
    server.sendHeader("Location", "/");
    server.send(303);
}

void setup() {
    Serial.begin(115200);
    delay(1000);

    // 1. Initialize LittleFS
    if (!LittleFS.begin(true)) {
        Serial.println("LittleFS Mount Failed");
        return;
    }
    if (!LittleFS.exists(CSV_FILENAME)) {
        File file = LittleFS.open(CSV_FILENAME, FILE_WRITE);
        if (file) {
            file.println("timestamp_ms,rms_total,rms_high_4khz,hf_ratio,kurtosis");
            file.close();
        }
    }

    // 2. Connect Wi-Fi & Start HTTP Server
    WiFi.mode(WIFI_STA);
    WiFi.begin(WIFI_SSID, WIFI_PASSWORD);
    Serial.print("Connecting to Wi-Fi");
    while (WiFi.status() != WL_CONNECTED) {
        delay(500);
        Serial.print(".");
    }
    Serial.println("\nConnected! IP Address: " + WiFi.localIP().toString());

    server.on("/", handleRoot);
    server.on("/download", handleDownload);
    server.on("/clear", handleClear);
    server.begin();

    // 3. Start I2S Audio Capture
    logBuffer.reserve(4096);
    setup_i2s_dma();
}

void loop() {
    // Service HTTP requests
    server.handleClient();

    // Read 100 ms of I2S audio via DMA
    size_t bytes_read = 0;
    esp_err_t res = i2s_channel_read(rx_handle, i2s_dma_buf, sizeof(i2s_dma_buf), &bytes_read, 10);

    if (res == ESP_OK && bytes_read > 0 && isLogging) {
        size_t frames = bytes_read / (2 * sizeof(int32_t));

        const float alpha = 0.656f; // ~4.0 kHz High-Pass cutoff at 48 kHz
        static float prev_x = 0.0f;
        static float prev_y = 0.0f;

        double sum_sq_total = 0.0;
        double sum_sq_hf = 0.0;
        double sum_fourth_hf = 0.0;

        for (size_t i = 0; i < frames; i++) {
            int32_t raw_sample = i2s_dma_buf[i * 2] >> 8;
            float x = (float)raw_sample / 8388608.0f;

            float y = alpha * (prev_y + x - prev_x);
            prev_x = x;
            prev_y = y;

            sum_sq_total += (double)x * x;
            double y2 = (double)y * y;
            sum_sq_hf += y2;
            sum_fourth_hf += y2 * y2;
        }

        float rms_total = sqrt(sum_sq_total / frames);
        float rms_hf = sqrt(sum_sq_hf / frames);
        float hf_ratio = (rms_total > 1e-6f) ? (rms_hf / rms_total) : 0.0f;
        double variance_hf = sum_sq_hf / frames;
        float kurtosis = (variance_hf > 1e-12) ? (float)((sum_fourth_hf / frames) / (variance_hf * variance_hf)) : 0.0f;

        char row[80];
        snprintf(row, sizeof(row), "%lu,%.6f,%.6f,%.4f,%.2f\n",
                 millis(), rms_total, rms_hf, hf_ratio, kurtosis);

        logBuffer += row;
        bufferedRowCount++;

        if (bufferedRowCount >= FLUSH_ROWS) {
            flushLogToFlash();
        }
    }
}
```

---

### 3. Practical Field Tip for Wi-Fi on a Pump
* **Station vs. Access Point (AP) Mode:** If the water jet pump is outdoors or in a mechanical room without router coverage, replace `WiFi.mode(WIFI_STA)` and `WiFi.begin(...)` with **`WiFi.softAP("PumpSensor", "12345678")`**. Your phone or laptop can then connect directly to the ESP32-C6 at `http://192.168.4.1` to download the CSV.
* **Large File Partition:** If you want more than the default ~1.5 MB LittleFS space on your 8MB flash, you can drop a custom 3-line `partitions.csv` file into your Arduino sketch folder to allocate **6.5 MB** to LittleFS.

---

If you want to customize this further for deployment, let me know:

• Whether the ESP32 will run in Access Point (AP) mode (no router nearby) or connect to an existing Wi-Fi network

• If you'd like the 3-line partitions.csv file to unlock the full 6.5 MB of flash storage on your 8MB board

I can adjust the network setup or provide the partition table.

---

#### ESP32-S3 Safe GPIO & Peripheral Reference

| GPIO | Default / Special Function | Safe for I2S? | Notes & Restrictions |
| :--- | :--- | :--- | :--- |
| **GPIO 1–2** | `ADC1` / Touch | **Yes** | Completely safe general I/O |
| **GPIO 3** | Strapping Pin (JTAG source) | Caution | Avoid external pull-ups/downs at boot |
| **GPIO 4–7** | `ADC1` / Touch | **Yes** | Recommended safe block for I2S (`GPIO 4, 5, 6, 7`) |
| **GPIO 8–9** | Default I2C SDA / SCL | **Yes** | Completely safe general I/O |
| **GPIO 10–18** | `ADC1` / `ADC2` / SPI | **Yes** | Completely safe general I/O |
| **GPIO 19–20** | Native USB D- / D+ | **Avoid** | Reassigning disables native USB OTG / JTAG |
| **GPIO 21** | General I/O | **Yes** | Safe general I/O |
| **GPIO 26–32** | Internal SPI Flash / PSRAM | **Do Not Use** | Connected to internal memory; not broken out |
| **GPIO 33–37** | Octal PSRAM (on R8 boards) | **Avoid** | **Unavailable** if your module has 8MB Octal PSRAM (e.g., `N8R8`) |
| **GPIO 38–42** | General I/O / JTAG | **Yes** | Safe (`GPIO 38` or `48` drives onboard RGB LED on DevKitC-1) |
| **GPIO 43–44** | Default `UART0` TX / RX | Caution | Used by USB-to-UART bridge on DevKitC-1 boards |
| **GPIO 45–46** | Strapping Pins | **Avoid** | `GPIO 45` sets VDD_SPI voltage; `GPIO 46` is input-only boot strap |
| **GPIO 47–48** | General I/O | **Yes** | Safe (`GPIO 48` drives RGB LED on v1.0 DevKitC-1) |

---

### How to Be 100% Certain on Your Specific Board
1. **Read the laser engraving on the silver metal shield:** It will explicitly say `ESP32-C6-WROOM-1` (or `MINI-1`) or `ESP32-S3-WROOM-1`.
2. **Check the silkscreen pin numbers on the PCB:**
   * If you see pin numbers going up to **38–48** (like `38`, `39`, `40`, `47`, `48`), you have an **ESP32-S3**.
   * If the highest GPIO number printed on the board is **23** (no 30s or 40s), you have an **ESP32-C6**.

---

If you read the exact text laser-etched on your module's silver shield (or share a photo of the board), I can confirm the exact variant and lock down your final pin mapping.

---

**Your board is an official [Espressif ESP32-C6-DevKitC-1 v1.2](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32c6/esp32-c6-devkitc-1/user_guide.html "Espressif ESP32-C6-DevKitC-1 v1.2 User Guide") (with an 8MB `ESP32-C6-WROOM-1` module).**

That clears up the "S6" confusion completely—the silkscreen on the back of your PCB explicitly confirms it is the **ESP32-C6-DevKitC-1 V1.2**. Every pin label printed along the bottom of your board matches the official Espressif header layout, and **our previous I2S wiring (`GPIO 0, 1, 2, 3`) works directly on this board without any code changes.**

---

### Exact Physical Pinout for Your Board (`ESP32-C6-DevKitC-1 v1.2`)

Looking at the **top** of the board (component side up, USB ports pointing **down** toward you):

#### Left Header (`J1` — Top to Bottom, toward USB ports)

| Physical Pin # | PCB Label | Function / GPIO | Cavitation Logger Role |
| :--- | :--- | :--- | :--- |
| **1** | `3V3` | 3.3V Power Output | Connect to **PCM1808 `3.3V`** & diode clamp |
| **2** | `3V3` | 3.3V Power Output | Spare 3.3V |
| **3** | `RST` | Reset (`CHIP_PU`) | Do not use |
| **4** | `4` | `GPIO 4` (Strapping / ADC1_CH4) | Leave unconnected |
| **5** | `5` | `GPIO 5` (Strapping / ADC1_CH5) | Leave unconnected |
| **6** | `6` | `GPIO 6` (ADC1_CH6 / I2C SDA) | Safe spare GPIO |
| **7** | `7` | `GPIO 7` (I2C SCL) | Safe spare GPIO |
| **8** | `0` | `GPIO 0` (ADC1_CH0) | **Connect to PCM1808 `SCK` (MCLK)** |
| **9** | `1` | `GPIO 1` (ADC1_CH1) | **Connect to PCM1808 `BCK` (BCLK)** |
| **10** | `8` | `GPIO 8` (Strapping / RGB LED) | Avoid (onboard WS2812 LED) |
| **11** | `10` | `GPIO 10` | Safe spare GPIO |
| **12** | `11` | `GPIO 11` | Safe spare GPIO |
| **13** | `2` | `GPIO 2` (ADC1_CH2) | **Connect to PCM1808 `LRCK` (WS)** |
| **14** | `3` | `GPIO 3` (ADC1_CH3) | **Connect to PCM1808 `DOUT` (DIN)** |
| **15** | `5V` | 5V Power (from USB) | Connect to **PCM1808 `5V` / `VCC`** |
| **16** | `G` | Ground (`GND`) | **Common GND (PCM1808 & Piezo `-`)** |

#### Right Header (`J3` — Top to Bottom, toward USB ports)

| Physical Pin # | PCB Label | Function / GPIO | Notes |
| :--- | :--- | :--- | :--- |
| **1** | `G` | Ground (`GND`) | Common Ground |
| **2** | `TX` | `GPIO 16` (`UART0_TXD`) | Used by USB-to-UART bridge |
| **3** | `RX` | `GPIO 17` (`UART0_RXD`) | Used by USB-to-UART bridge |
| **4** | `15` | `GPIO 15` (Strapping) | Avoid at boot |
| **5** | `23` | `GPIO 23` | Safe spare GPIO |
| **6** | `22` | `GPIO 22` | Safe spare GPIO |
| **7** | `21` | `GPIO 21` | Safe spare GPIO |
| **8** | `20` | `GPIO 20` | Safe spare GPIO |
| **9** | `19` | `GPIO 19` | Safe spare GPIO |
| **10** | `18` | `GPIO 18` | Safe spare GPIO |
| **11** | `9` | `GPIO 9` (`BOOT` button) | Avoid (boot strapping pin) |
| **12** | `G` | Ground (`GND`) | Common Ground |
| **13** | `13` | `GPIO 13` (Native `USB D+`) | Avoid (keeps native USB active) |
| **14** | `12` | `GPIO 12` (Native `USB D-`) | Avoid (keeps native USB active) |
| **15** | `G` | Ground (`GND`) | Common Ground |
| **16** | `NC` | Not Connected | No electrical connection |

---

### Convenience Note on Your Wiring
Notice that on your **Left Header (`J1`)**, all the pins you need for the **PCM1808** are clustered right next to each other near the USB end of the board (`0`, `1`, `2`, `3`, `5V`, `G`), plus `3V3` at the top end of the same header. You can wire the entire PCM1808 breakout using just one side of the dev board.

*(Also note the two-pin header `J5` sticking out of the back of your board in the photo—make sure the black jumper cap stays installed across those two pins, as `J5` is the current-measurement jumper that feeds `3.3V` power to the ESP32-C6 module).*

---

If you are ready to wire this up or test the firmware, let me know:

• Which PCM1808 breakout board you are using (purple or green PCB) so we can verify its MD0/MD1/FMT jumper pads

• If you'd like the custom partitions.csv file to maximize the 8MB flash storage on your ESP32-C6-DevKitC-1

I can confirm the exact jumper settings for your ADC module or provide the partition file.
