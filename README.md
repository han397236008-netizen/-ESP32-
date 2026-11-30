# -ESP32-
制作 ESP32 桌面气象站/电子日历，最推荐“ESP32-S3 + 0.96寸 OLED（SSD1306）+ 心知天气 API + NTP 网络对时”的纯软件联网方案——零额外传感器焊接，仅需 4 根杜邦线即可在屏幕上实时显示网络时间、日期、实时天气与室内外温度。

一、 硬件清单与接线表（共 4 根线）

如果你手头已有 ESP32-S3 和一块常见的 4针 I2C 接口 0.96寸 OLED 屏幕，按如下方式连接即可：

0.96寸 OLED 引脚	接 ESP32-S3 引脚	说明
GND	GND	电源负极
VCC	3.3V	电源正极（支持 3.3V~5V）
SCL	GPIO 9	I2C 时钟线
SDA	GPIO 8	I2C 数据线

可选扩展：若想同时监测室内温湿度，可再买一个 SHT30（或 AHT20）I2C 温湿度传感器，直接并联到同样的 3.3V、GND、GPIO 8、GPIO 9 上即可（I2C 支持多设备挂载）。

二、 准备工作（软件库与免费天气 Key）

1. 安装 Arduino 依赖库（在 Arduino IDE 左侧“库管理”中搜索安装）：
	• Adafruit SSD1306（安装时提示关联安装 Adafruit GFX Library 请一并确认）
	• ArduinoJson（建议安装 v7.x 最新版，用于解析天气接口返回的 JSON 数据）
2. 获取免费天气 API Key：
	• 注册 心知天气官网（个人免费版永久免费，每分钟 20 次请求完全够用），在控制台创建一个“免费版”应用，复制你的 私钥（Private Key）。

三、 完整可运行源码（Arduino 框架）

代码自动连接 Wi-Fi，每秒刷新本地时间，每 10 分钟通过 HTTPS 请求一次最新天气数据并显示在 OLED 屏幕上：
cpp
#include <WiFi.h>
#include <HTTPClient.h>
#include <ArduinoJson.h>
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#include "time.h"

// ================= 1. 用户配置区（请修改此处） =================
const char* ssid = "你的WiFi名称";
const char* password = "你的WiFi密码";

// 心知天气私钥与城市（支持拼音如 "beijing"、"shanghai" 或 "tokyo"）
String apiKey = "你的心知天气私钥";
String city = "beijing";

// NTP 时间服务器与时区设置（北京时间 UTC+8 为 28800；日本时间 UTC+9 为 32400）
const char* ntpServer = "://aliyun.com";
const long gmtOffset_sec = 8 * 3600; 
const int daylightOffset_sec = 0;

// ================= 2. 屏幕与引脚配置 =================
#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
#define OLED_SDA 8
#define OLED_SCL 9

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);

// 全局天气变量
String weatherText = "Loading...";
String temperature = "--";
unsigned long lastWeatherUpdate = 0;
const unsigned long weatherInterval = 10 * 60 * 1000; // 每 10 分钟更新一次天气

void setup() {
  Serial.begin(115200);

  // 初始化 I2C 与 OLED 屏幕
  Wire.begin(OLED_SDA, OLED_SCL);
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println("OLED 初始化失败，请检查接线或 I2C 地址（0x3C/0x3D）");
    while (true);
  }

  display.clearDisplay();
  display.setTextColor(SSD1306_WHITE);
  display.setTextSize(1);
  display.setCursor(0, 20);
  display.println("Connecting WiFi...");
  display.display();

  // 连接 Wi-Fi
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("\nWiFi 已连接！");

  // 初始化 NTP 网络对时
  configTime(gmtOffset_sec, daylightOffset_sec, ntpServer);

  // 首次开机立即获取天气
  fetchWeather();
}

void loop() {
  // 定时更新天气（每 10 分钟）
  if (millis() - lastWeatherUpdate >= weatherInterval) {
    fetchWeather();
  }

  // 每秒刷新屏幕显示的时间与天气
  updateDisplay();
  delay(1000);
}

// ================= 获取心知天气数据 =================
void fetchWeather() {
  if (WiFi.status() != WL_CONNECTED) return;

  HTTPClient http;
  // language=en 避免 OLED 默认英文字库乱码（如需中文需加载中文字库）
  String url = "http://seniverse.com" + apiKey +
               "&location=" + city + "&language=en&unit=c";

  http.begin(url);
  int httpCode = http.GET();

  if (httpCode == HTTP_CODE_OK) {
    String payload = http.getString();
    JsonDocument doc;
    DeserializationError error = deserializeJson(doc, payload);

    if (!error) {
      weatherText = doc["results"][0]["now"]["text"].as<String>();
      temperature = doc["results"][0]["now"]["temperature"].as<String>();
      lastWeatherUpdate = millis();
      Serial.printf("天气更新成功: %s, %s°C\n", weatherText.c_str(), temperature.c_str());
    } else {
      Serial.println("JSON 解析失败");
    }
  } else {
    Serial.printf("HTTP 请求失败，错误码: %d\n", httpCode);
  }
  http.end();
}

// ================= 刷新 OLED 界面布局 =================
void updateDisplay() {
  struct tm timeinfo;
  if (!getLocalTime(&timeinfo)) {
    Serial.println("等待 NTP 时间同步...");
    return;
  }

  display.clearDisplay();

  // 1. 顶部：日期与星期 (例如: 2026-11-30 Mon)
  char dateStr[24];
  strftime(dateStr, sizeof(dateStr), "%Y-%m-%d %a", &timeinfo);
  display.setTextSize(1);
  display.setCursor(10, 2);
  display.print(dateStr);

  // 分割线
  display.drawLine(0, 14, 128, 14, SSD1306_WHITE);

  // 2. 中部：大号时钟 (例如: 20:15:30)
  char timeStr[16];
  strftime(timeStr, sizeof(timeStr), "%H:%M:%S", &timeinfo);
  display.setTextSize(2);
  display.setCursor(16, 22);
  display.print(timeStr);

  // 分割线
  display.drawLine(0, 44, 128, 44, SSD1306_WHITE);

  // 3. 底部：城市、天气状况与温度
  display.setTextSize(1);
  display.setCursor(4, 51);
  display.print(city);
  display.print(": ");
  display.print(weatherText);
  display.print(" ");
  display.print(temperature);
  display.print("C");

  display.display();
}
