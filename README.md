# esp32-battery-management-system
ESP32-based Battery Management System monitoring voltage, current and temperature of a 6-cell pack, with fault protection and CAN telemetry (in progress)
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

LiquidCrystal_I2C lcd(0x27, 16, 2);

// Pins
#define VOLTAGE_PIN 34
#define CURRENT_PIN 35
#define TEMP_PIN    32

#define RELAY_PIN   25
#define LED_PIN     26   // Red LED (fault)
#define BUZZER_PIN  27
#define GREEN_LED   33   // ✅ NEW Green LED

// ADC
const float VREF = 3.3;
const int ADC_RES = 4095;

// Voltage Divider
const float R1 = 100000.0;
const float R2 = 10000.0;

// ACS712
const float OFFSET = 2.5;
const float SENS = 0.185;

// Limits
const float MAX_V = 11.4;
const float MIN_V = 7.0;
const float MAX_I = 2.0;
const float MAX_T = 50.0;

// Screen control
unsigned long lastSwitch = 0;
bool screen = 0;
bool lastScreen = 1;
const int delayTime = 4000;

// ADC averaging
float readADC(int pin) {
  long sum = 0;
  for (int i = 0; i < 10; i++) {
    sum += analogRead(pin);
    delay(2);
  }
  return sum / 10.0;
}

void setup() {
  Serial.begin(115200);

  pinMode(RELAY_PIN, OUTPUT);
  pinMode(LED_PIN, OUTPUT);
  pinMode(BUZZER_PIN, OUTPUT);
  pinMode(GREEN_LED, OUTPUT);  // ✅ NEW

  digitalWrite(RELAY_PIN, HIGH); // relay OFF

  Wire.begin(21, 22);

  lcd.init();
  lcd.backlight();

  lcd.setCursor(0, 0);
  lcd.print("BMS STARTING");
  delay(2000);
  lcd.clear();
}

void loop() {

  // 🔋 Voltage
  float rawV = readADC(VOLTAGE_PIN);
  float vOut = (rawV * VREF) / ADC_RES;
  float voltage = vOut * ((R1 + R2) / R2);

  // ⚡ Current
  float rawC = readADC(CURRENT_PIN);
  float vCur = (rawC * VREF) / ADC_RES;
  float current = (vCur - OFFSET) / SENS;
  if (abs(current) < 0.05) current = 0;

  // 🌡 Temperature
  float rawT = readADC(TEMP_PIN);
  float vTemp = (rawT * VREF) / ADC_RES;
  float temp = vTemp * 100;

  // 🔋 SOC
  float soc = ((voltage - MIN_V) / (MAX_V - MIN_V)) * 100;
  soc = constrain(soc, 0, 100);

  // ⚠️ Fault detection
  bool fault = false;
  String status = "NORMAL";

  if (voltage > MAX_V) { fault = true; status = "OVERVOLT"; }
  else if (voltage < MIN_V) { fault = true; status = "UNDERVOLT"; }
  else if (current > MAX_I) { fault = true; status = "OVERCUR"; }
  else if (temp > MAX_T) { fault = true; status = "OVERTEMP"; }

  // 🔁 Relay + Indicators
  digitalWrite(RELAY_PIN, fault ? HIGH : LOW);   // Relay OFF on fault
  digitalWrite(LED_PIN, fault ? HIGH : LOW);     // Red LED ON on fault
  digitalWrite(BUZZER_PIN, fault ? HIGH : LOW);  // Buzzer ON on fault

  // ✅ GREEN LED LOGIC (NORMAL ONLY)
  digitalWrite(GREEN_LED, fault ? LOW : HIGH);

  // ⏱ Screen switching
  if (millis() - lastSwitch > delayTime) {
    screen = !screen;
    lastSwitch = millis();
  }

  // Update LCD only when screen changes
  if (screen != lastScreen) {
    lcd.clear();
    lastScreen = screen;
  }

  // 🖥 DISPLAY
  if (screen == 0) {
    lcd.setCursor(0, 0);
    lcd.print("V:");
    lcd.print(voltage, 1);
    lcd.print(" I:");
    lcd.print(current, 1);
    lcd.print("   ");

    lcd.setCursor(0, 1);
    lcd.print("T:");
    lcd.print(temp, 0);
    lcd.print(" ");

    if (!fault) lcd.print("NORMAL ");
    else lcd.print(status + " ");
  }
  else {
    lcd.setCursor(0, 0);
    lcd.print("Battery Level ");

    lcd.setCursor(0, 1);
    lcd.print("SOC:");
    lcd.print((int)soc);
    lcd.print("%     ");
  }

  delay(200);
}
