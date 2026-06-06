int IN1 = 13;
int IN2 = 15;
int IN3 = 2;
int IN4 = 4;

int stepsPerRevolution = 512;
int stepDelay = 3000; 

int forwardSeq[4][4] = {{1, 0, 0, 0},
                        {0, 1, 0, 0},
                        {0, 0, 1, 0},
                        {0, 0, 0, 1}};
                        
int reverseSeq[4][4] = {{0, 0, 0, 1},
                        {0, 0, 1, 0},
                        {0, 1, 0, 0},
                        {1, 0, 0, 0}}; 

void setup() {
  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);
}

void loop() {
  for(int i = 0; i < stepsPerRevolution; i++) {
    for(int step = 0; step < 4; step++) {
      digitalWrite(IN1, forwardSeq[step][0]);
      digitalWrite(IN2, forwardSeq[step][1]);
      digitalWrite(IN3, forwardSeq[step][2]);
      digitalWrite(IN4, forwardSeq[step][3]);
      delayMicroseconds(stepDelay);
    }
  }
  delay(2000);
  
  for(int i = 0; i < stepsPerRevolution; i++) {
    for(int step = 0; step < 4; step++) {
      digitalWrite(IN1, reverseSeq[step][0]);
      digitalWrite(IN2, reverseSeq[step][1]);
      digitalWrite(IN3, reverseSeq[step][2]);
      digitalWrite(IN4, reverseSeq[step][3]);
      delayMicroseconds(stepDelay);
    }
  }
  delay(2000);
}
