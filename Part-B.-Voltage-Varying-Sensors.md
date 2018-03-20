# **Problem 1. Distance Sensor**
**a. Describe the voltage change over the sensing range of the sensor. A sketch of voltage vs. distance would work also. Does it match up with what you expect from the datasheet?**

For this portion of the lab, we chose to experiment measuring distance using the VL53L0X sensor instead of the IR distance sensor. The main difference between these two sensors is that the IR distance sensor produces an analog voltage that would be fed into one of the Arduinos analog input pins, whereas the VL53L0X produces a digital output that is transmitted to the Arduino over its I2C bus (pins A4 & A5 on the MetroMini). Using the Adafruit_VL53L0X library, we were able to acquire measurements through a custom data object that allowed for distance to be immediately translated into millimeters. The sensor produced reliable data for distances ranging from about 35 mm to 400 mm.

![distance_sensor](https://ibb.co/fRCUec)

```
#include "Adafruit_VL53L0X.h"
#include <LiquidCrystal.h>

// initialize the library by associating any needed LCD interface pin
// with the arduino pin number it is connected to
const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

Adafruit_VL53L0X lox = Adafruit_VL53L0X();

void setup() {
  lcd.begin(16, 2);
  Serial.begin(115200);
  // wait until serial port opens for native USB devices
  while (! Serial) {
    delay(1);
  }
  
  Serial.println("Adafruit VL53L0X test");
  if (!lox.begin()) {
    Serial.println(F("Failed to boot VL53L0X"));
    while(1);
  }
  // power 
  Serial.println(F("VL53L0X API Simple Ranging example\n\n")); 
  lcd.print("Distance (mm):");
}


void loop() {
  VL53L0X_RangingMeasurementData_t measure;
  
  Serial.print("Reading a measurement... ");
  lox.rangingTest(&measure, false); // pass in 'true' to get debug data printout!

  if (measure.RangeStatus != 4) {  // phase failures have incorrect data
    Serial.print("Distance (mm): ");
    Serial.println(String(measure.RangeMilliMeter));
    lcd.setCursor(0,1);
    lcd.print("    ");
    lcd.setCursor(0,1);
    lcd.print(String(measure.RangeMilliMeter));
  } else {
    Serial.println(" out of range ");
  }
    
  delay(100);
}
```