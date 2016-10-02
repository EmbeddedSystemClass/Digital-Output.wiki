# จับแนวคิด OOP มาลง Arduino (ก้าวแรกสู่การพัฒนา Library) 

__***** ก่อนอื่นต้องบอกก่อนนะครับว่า Library ส่วนใหญ่ของ Arduino นั้นเป็น OOP อยู่แล้ว ที่นำมาเสนอนี้ ก็เพราะอยากเห็นนักพัฒนาซอฟท์แวร์ไทย โดยเฉพาะบน Embedded System ได้หันมาทำ Library ใช้เองและแจกจ่ายกันมากขึ้นครับ********__

การ พัฒนา Firmware บนไมโครคอนโทรลเลอร์ ก้าวมาอีกขั้น เมื่อเราสามารถเขียนโปรแกรมด้วยภาษาเชิงวัตถุอย่างภาษา C++ บนไมโครคอนโทรลเลอร์ขนาด 8 บิต ยอดนิยม ตระกูล AVR ด้วย toolchain ของ GCC โดยในบทความนี้จะไม่ลงรายละเอียดของ toolchain ดังกล่าว

การเขียนโปรแกรมเชิงวัตถุ หมายถึงการทำให้รายละเอียดเล็กๆ น้อยๆ (ทาง hardware) ถูกซ่อนเอาไว้ภายใน "วัตถุทางซอฟท์แวร์" ดังนั้น ผู้พัฒนา sketch ของ Arduino ไม่จำเป็นต้องรู้รายละเอียดทางด้าน hardware เลยก็ได้ เช่นกรณีศึกษาที่จะพูดถึงต่อไปนี้

## กรณีศึกษา: จับ LED มาเป็นวัตถุทาง software

โดยปกติ การเขียนโปรแกรมควบคุม LED ก็คือการเขียนโปรแกรมควบคุม GPIO อย่างง่ายบนไมโครคอนโทรลเลอร์ เรามักจะสั่งพอร์ตนั้นๆ โดยตรง ซึ่งก็ไม่มีอะไรเสียหาย เพราะมันทำงานได้ตามที่ต้องการ แต่หากเราพยายามเปลี่ยนแนวคิด มาเป็นการเขียนโปรแกรมเชิงวัตถุ เราก็ต้องยอมทำใจ "ลืม" คำสั่งทางด้าน GPIO ชั่วคราว แล้วหันมาใช้งาน LED อย่างที่เรามองเห็นมันในชีวิตจริง เช่น

ถ้าเราอยากให้ LED ติด เราก็สั่งด้วยคำสั่ง LED1.On(); ถ้าอยากให้ดับก็สั่ง LED1.Off(); อย่างที่ภาษาระดับสูงเขาทำกัน แถมเรายังสั่ง LED.Dim(30); เมื่อต้องการหรี่แสง LED ให้เหลือแค่ 30% เป็นต้น

## ออกแบบวัตถุตามแนวคิดที่ต้องการ

มาดูสิ่งที่เราต้องทำกัน อันดับแรก เราต้องกำหนดแนวคิดของอุปกรณ์ของเราก่อน ในที่นี้ก็คือ LED ว่ามีคุณสมบัติ (properties)อะไร หรือพฤติกรรม (Functions หรือ Methods) อะไรบ้าง ซึ่งในตัวอย่างนี้ สามารถวาดเป็นแผนผัง class diagram ได้ดังรูป

<p align="center">
  <img src="https://github.com/EmbeddedSystemClass/Digital-Output/blob/master/imgs/led.jpg">
</p>
 
จาก class diagram ก็พอจะบอกได้ว่า คลาสของเราคือ LED มีคุณสมบัติอย่างหนึ่งคือขา ledPin เราใช้กำหนดว่ามันต่ออยู่กับขาใดของ Arduino นอกจากนั้น LED ของเรามีความสามารถ 4 อย่างคือ On() หมายถึงให้ LED สว่าง,  Off() หมาย ถึงให้ LED ดับ,   Flash() ให้ LED กระพริบ ในคำสั่งเดียว  และ Init(int pin) ใช้ในการกำหนดหมายเลขขาที่ต่อ LED  (ในขั้นตอนนี้ยังไม่ต้องคิดว่าจะเขียนโค้ดอย่างไร แค่ออกแบบให้สอดคล้องกับ LED ในโลกแห่งความเป็นจริงก่อนก็พอ)

## ลงมือเขียน code

 เพื่อไม่ให้เสียเวลา เราลองมาดูส่วนของการประกาศคลาสกันครับ (ว่างๆ จะมาอธิบายให้ละเอียด)

 ```cpp
    class LED
    {
        int ledPin;
      public:
        LED(int pin);
        LED();
        void Init(int pin);
        void On();
        void Off();
        void Flash();
    };
 ```




ส่วนของการ implement (แปะไว้ก่อน ค่อยมาสาธยาย)

```cpp
LED::LED(int pin)
{
  ledPin = pin;
  pinMode(pin, OUTPUT); // set LED  pin as OUTPUT
}

LED::LED()
{
}

void LED::On()
{
  digitalWrite(ledPin, HIGH);
}

void LED::Init(int pin)
{
  ledPin = pin;
  pinMode(pin, OUTPUT); // set LED  pin as OUTPUT
}

void LED::Off()
{
  digitalWrite(ledPin, LOW);
}

void LED::Flash()
{
  On();
  delay(10);
  Off();
  delay(1000);
}
 
```

## เขียนรวมกันในรูปแบบของ Arduino sketch

หากยังไม่อยากเขียนโค้ดแบบแยกโฟลเดอร์ (เช่นเดียวกับ library ที่มีให้ดาวน์โหลดมา add กับ Arduino IDE) ก็สามารถเขียนรวมใน sketch ของ Arduino ได้เลยครับ

 * ผู้อ่านสามารถ copy โปรแกรมต่อไปนี้ไปวางใน sketch แล้วลองรันได้เลยครับ
 * ใน sketch นี้ใช้ LED บนบอร์ดเลยครับ Led ต่ออยู่ที่ขา 13
 * หากต้องการให้ LED ติด ก็สั่ง ```led1.On();```
 * หากต้องการให้ LED ดับ ก็สั่ง ```led1.Off();```

```cpp
 LED::LED(int pin)
// LED.h
class LED
{
    int ledPin;
  public:
    LED(int pin);
    LED();
    void Init(int pin);
    void On();
    void Off();
    void Flash();

};
//-------------------------------------------------------
// LED.cpp
LED::LED(int pin)
{
  ledPin = pin;
  pinMode(pin, OUTPUT); // set LED  pin as OUTPUT
}
LED::LED()
{
}
void LED::On()
{
  digitalWrite(ledPin, HIGH);
}
void LED::Init(int pin)
{
  ledPin = pin;
  pinMode(pin, OUTPUT); // set LED  pin as OUTPUT
}

void LED::Off()
{
  digitalWrite(ledPin, LOW);
}

void LED::Flash()
{
  On();
  delay(10);
  Off();
  delay(1000);
}
//-----------------------------------------------------
  LED led1;  // สร้าง object ของ LED มาตัวหนึ่ง
void setup() {
  // put your setup code here, to run once:
  led1.Init(13); // กำหนดให้ต่อที่ขา 13 ของ Arduino 
}

void loop() {
  // put your main code here, to run repeatedly:
  led1.Flash(); // สั่งให้กระพริบ ไม่รู้จบ โค้ดอยู่ใน void LED::Flash()
}
 
```


## การใช้งานคลาสที่เราสร้างขึ้น
   เมื่อเราสร้างคลาสเสร็จแล้ว ก็สามารถนำมาใช้งานได้ตามความต้องการ เช่นเรามี LED ต่ออยู่บนบอร์ด 3 ดวง ซึ่งกำหนดชื่อเป็น LED1, LED2, LED3 ตามลำดับ เราก็สามารถแก้โปรแกรมได้เป็นดังต่อไปนี้

```cpp
// ส่วนบนเป็นของ LED.h และ LED.cpp ไม่ได้ยกมาครับ

//-----------------------------------------------------
  LED led1;  // สร้าง object ของ LED ตัวที่หนึ่ง
  LED led2;  // สร้าง object ของ LED ตัวที่สอง
  LED led3;  // สร้าง object ของ LED ตัวที่สาม

void setup() {
  // put your setup code here, to run once:
  led1.Init(13); // กำหนดให้ต่อที่ขา 13 ของ Arduino
  led2.Init(12); // กำหนดให้ต่อที่ขา 12 ของ Arduino
  led3.Init(11); // กำหนดให้ต่อที่ขา 11 ของ Arduino
 
}

void loop() {
  // put your main code here, to run repeatedly:
  led1.Flash(); // สั่งให้กระพริบ ไม่รู้จบ โค้ดอยู่ใน void LED::Flash()
  led2.On();
  delay(1000);
  led3.On();
  // .... แล้วแต่จะใช้งานเลยครับ
}
```
ส่วนใครจะสร้าง object เป็น Array ก็ตามสะดวกเลยครับ 
