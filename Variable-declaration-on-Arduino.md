`int switchState=0;` //se la variabile puo essere o 0 o 1 ad esempio. Oppure HIGH o LOW dopo un comando digitalRead()
`const int sensorPin= A0;` // per dichiarare un valore costante ad esempio di un PIN, nel caso A0
`const float baselineTemp= 20.0` //per definire un valore costante con decimali
`int sensorVal= analogRead(sensorPin);`// definisce come intero sensorVal, che infatti con analogRead() varia da 0 a 1023
