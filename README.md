# Basic-electronics-project-5
Capacitors 
// Capacitor Timer Reader on ESP32

const int capPin = 32;  // Analog pin connected to capacitor

void setup() {
  Serial.begin(115200);  // Start serial communication
}

void loop() {
  int capValue = analogRead(capPin);  // Read capacitor voltage
  
  Serial.print("Capacitor Voltage Reading: ");
  Serial.println(capValue);
  
  delay(200);  // Small delay for readability
}
