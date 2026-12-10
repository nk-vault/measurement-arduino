const int TRIG_PIN = 9;
const int ECHO_PIN = 10;

// 1. Measure the distance from your HC-SR04 down to the empty table (in cm) and put it here:
const float SENSOR_HEIGHT_CM = 15.0; 

// 2. Enter your test block's base length & width (in cm) for instant Volume & Surface Area:
const float BASE_LENGTH_CM = 5.0;
const float BASE_WIDTH_CM  = 4.0;

void setup() {
  Serial.begin(9600);
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
  Serial.println("Live Object Dimension Analyzer Ready!");
}

void loop() {
  // Trigger the HC-SR04 ultrasonic burst
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  // Measure echo return time (25 ms timeout)
  long duration = pulseIn(ECHO_PIN, HIGH, 25000);
  float distanceCm = (duration * 0.0343) / 2.0; // Speed of sound ~0.0343 cm/us

  // Calculate Object Height = Sensor Mounting Height - Measured Distance
  float heightCm = SENSOR_HEIGHT_CM - distanceCm;
  if (heightCm < 0.5 || duration == 0) {
    heightCm = 0.0; // Nothing on the table under the sensor
  }

  // Calculate Volume and Surface Area from measured Height
  float volumeCm3   = BASE_LENGTH_CM * BASE_WIDTH_CM * heightCm;
  float surfAreaCm2 = (heightCm > 0) 
    ? 2.0 * ((BASE_LENGTH_CM * BASE_WIDTH_CM) + (BASE_LENGTH_CM * heightCm) + (BASE_WIDTH_CM * heightCm))
    : 0.0;

  // Classify Size
  String sizeClass = "NONE (Empty)";
  if (heightCm >= 0.5) {
    if (volumeCm3 < 60.0)       sizeClass = "SMALL";
    else if (volumeCm3 < 160.0) sizeClass = "MEDIUM";
    else                        sizeClass = "LARGE";
  }

  // Print all specifications every 500 ms
  Serial.print("Dist: ");     Serial.print(distanceCm, 1);  Serial.print(" cm | ");
  Serial.print("Height: ");   Serial.print(heightCm, 1);    Serial.print(" cm | ");
  Serial.print("L x W: ");    Serial.print(BASE_LENGTH_CM, 1); Serial.print("x"); Serial.print(BASE_WIDTH_CM, 1); Serial.print(" cm | ");
  Serial.print("Vol: ");      Serial.print(volumeCm3, 1);   Serial.print(" cm^3 | ");
  Serial.print("Area: ");     Serial.print(surfAreaCm2, 1); Serial.print(" cm^2 | ");
  Serial.print("Class: ");    Serial.println(sizeClass);

  delay(500);
}
