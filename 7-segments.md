# การใช้งาน 7 Segments ร่วมกับ microcontroller

![7 segment](https://github.com/EmbeddedSystemClass/Digital-Output/blob/master/imgs/7_segment_display_labeled.png?raw=true)

## แผนผังคลาส

|SevenSegment|
|-------------------|
| value : unsigned char <br> status: bool <br> segments_pin[8]: int<br>  common_pin  |
|+Show(number:char):void <br>  +On():void<br> +Off():void<br> +Init(.pins..):void|

## sevenseg.h
```cpp
class sevenSegment
{
 char value;   // segment value
 bool status;        // On/Off
 int segment[8];     // pin no for each segment
 int commonPin; // common pin number
        char Common;
 public:
 void Show(char number);
 void Display(char number);
 void On();
 void Off();
        void setCommon(char common);
 void Init(int sega, int segb, int segc,int segd,
 int sege,int segf, int segg,int segdp, int common);
};
```

## sevenseg.cpp
```cpp
#include "sevenseg.h"
#include "ssdecode.h"
#include "arduino.h"

void sevenSegment::Display(char value)
{
  for(int i = 0; i< 7; i++)
  {
    if(Common == 'c' || Common == 'C')
      digitalWrite(segment[i], num[value][i]);
    if(Common == 'a' || Common == 'A')
      digitalWrite(segment[i], ~num[value][i]);
  }
}
void sevenSegment::Show(char number)
{
    value = number;
    digitalWrite(commonPin, 1);
    Display(value);    
}
void sevenSegment::On()
{
 // turn on 7 segment
}
void sevenSegment::setCommon(char common)
{
  Common = common;
}
void sevenSegment::Off()
{
 // turn off 7 segment
}
void sevenSegment::Init(int sega, int segb,
 int segc,int segd,
 int sege,int segf,
 int segg,int segdp, 
 int common)
{
  segment[0] = sega;
  segment[1] = segb;
  segment[2] = segc;
  segment[3] = segd;
  segment[4] = sege;
  segment[5] = segf;
  segment[6] = segg;
  segment[7] = segdp;
  commonPin = common;
  for(int i = 0; i < 8; i++)
  {
    pinMode(segment[i], OUTPUT);  
  }
  pinMode(commonPin, OUTPUT);  
}

```

## 7 segment decode
```cpp
// Decode Table for 7 segments
/*
       a
     ----
  f |    | b
    |  g | 
     ----
  e |    | c
    | d  | 
     ----
*/
bool num[][7] = {
{1,1,1,1,1,1,0}, // 0
{0,1,1,0,0,0,0}, // 1
{1,1,0,1,1,0,1}, // 2
{1,1,1,1,0,0,1}, // 3
{0,1,1,0,0,1,1}, // 4
{1,0,1,1,0,1,1}, // 5
{1,0,1,1,1,1,1}, // 6
{1,1,1,0,0,0,0}, // 7
{1,1,1,1,1,1,1}, // 8
{1,1,1,1,0,1,1}  // 9
};
```

## main sketch
```cpp
#include "sevenseg.h"
sevenSegment ss1;
void setup() {
  // put your setup code here, to run once:
  ss1.Init(1,2,3,4,5,6,7,8,13);
  ss1.setCommon('c');
  
  Serial.begin(9600);
}
void loop() {
  int i = 0;
  for (i = 0; i< 10; i++)
  {
    ss1.Show(i);
    delay(50);
  }  
 }
```

