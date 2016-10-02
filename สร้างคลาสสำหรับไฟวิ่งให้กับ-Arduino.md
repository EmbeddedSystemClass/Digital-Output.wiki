# สร้างคลาสสำหรับไฟวิ่งให้กับ Arduino 

## แนวคิดในการทดลอง 
ในการทดลองไฟวิ่ง เราต้องต่อ LED ภายนอก จำนวน 4 ดวง เข้ากับบอร์ด Arduino เนื่องจากบนบอร์ดนั้นมี LED ให้เพียงดวงเดียว (ซึ่งต่อเข้ากับขา 13) โดยมีแผนผังในการต่อดังรูป

<p align = "center">
<img src = "https://github.com/EmbeddedSystemClass/Digital-Output/blob/master/imgs/Drawing1.png">
</p> 

## การออกแบบโปรแกรม
ส่วนของ software จะมีคลาสที่เราจะพัฒนาดังต่อไปนี้
<p align = "center">
<img src = "https://github.com/EmbeddedSystemClass/Digital-Output/blob/master/imgs/classLED.png">
</p> 

        

## การใช้งานโปรแกรม
เมื่อเรียกใช้ไฟวิ่ง LED จะต้องกำหนดขาก่อน  จากนั้นก็ init ตำแหน่งขาให้เรียบร้อย กำหนด pattern ของ LED ที่จะเริ่มต้นวิ่ง และ วิ่งเลย

## ตัวอย่างการใช้งาน
```cpp
// ประกาศตัวแปร global
LED led1;
LED led2;
LED led3;
LED led4;
LED_RUN ledrun;

// ใน setup()
led1.init(12);
led2.init(11);
led3.init(10);
led4.init(9);

ledr.Pattern("1000");
// LED ดวงที่ 1 จะติดเพียงดวงเดียว

// ใน loop()
ledr.RotateRight(); // led จะวิ่งไปทางขวา 1 ดวง
delay(1000);
```


## เริ่มลงมือเขียนโปรแกรมกันเลย



### คลาส LED
``` cpp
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

void LED::Off()
{
  digitalWrite(ledPin, LOW);
}


void LED::Init(int pin)
{
  ledPin = pin;
  pinMode(pin, OUTPUT); // set LED  pin as OUTPUT
}
```

### คลาส LED RUN
``` cpp
LED_RUN.h
class LED_RUN
{
  public: 
    void Pattern(String p);
    void RotateLeft(void);
    void RotateRight(void);
  private:
    unsigned char  iLed; 
};
```

## การออกแบบในระดับฟังก์ชัน
ในการใช้งานคลาส LED_RUN นี้ ควรจะง่ายต่อผู้ใช้ (ยากต่อผู้ออกแบบหน่อย ก็ไม่เป็นไร เพราะออกแบบและสร้างแค่ครั้งเดียว) ดังนั้น เราจะสร้างฟังก์ชันที่จะให้ผู้ใช้กำหนดรูปแบบของไฟวิ่งได้อย่างง่ายๆ เช่น เรียกใช้ Pattern("1000"); หมายถึงให้ LED มีการ "ติด-ดับ-ดับ-ดับ" เป็นต้น

การออกแบบเราต้องวิเคราะห์ String ที่รับเข้ามาแลัวกำหนดให้เป็นค่าของแต่ละบิต โดยในคลาส ```LED_RUN``` จะมีตัวแปร ```iLed``` เพื่อเก็บสถานะของการวิ่ง สามารถอธิบายได้ดังรูปต่อไปนี้

<p align = "center">
<img src = "https://github.com/EmbeddedSystemClass/Digital-Output/blob/master/imgs/pattern.png?raw=true">
</p> 

หลักการทำงานของฟังก์ชันนี้ก็คือ เราจะทำการวิเคราะห์ว่าตัวเลขที่กำหนดมาในตำแหน่งต่างๆ ของตัวแปร String มีค่าเป็นอักขระ ```'0'``` หรือ ```'1'``` เมื่อได้แล้วก็กำหนดค่าให้แต่ละบิตของตัวแปร iLed สามารถเขียนเป็นโปรแกรมได้ดังนี้

__***** หมายเหตุ โปรแกรมนี้ยังไม่ได้ตรวจเช็ค ในกรณีที่ป้อนเลขอื่นๆ ที่ไม่ใช่ '0' และ '1' เพื่อลดความซับซ้อนในการศึกษาของมือใหม่ *****__


### Pattern(String p)
```cpp
void LED_RUN::Pattern(String p) 
{
    iLed = 0;
    char  a = p[0];
    if(a == '1')
      iLed |= 0x08;
    a = p[1];
    if(a == '1')
      iLed |= 0x04;
    a = p[2];
    if(a == '1')
      iLed |= 0x02;
    a = p[3];
    if(a == '1')
      iLed |= 0x01;
}
```

 
### RotateLeft() : การหมุน LED ไปทางซ้าย 
การเลื่อน LED ไปทางซ้ายมือ เพื่อให้เกิดไฟวิ่ง
<p align = "center">
<img src = "https://github.com/EmbeddedSystemClass/Digital-Output/blob/master/imgs/rotateLeft.png">
</p> 


การเลื่อน LED ไปทางซ้าย จะทำในหน่วยความจำ ซึ่งทำให้ลดโอกาสในการผิดพลาดได้ เพราะเราจะใช้หน่วยความจำแค่ตำแหน่งเดียวเพื่อจดจำตำแหน่งในการวิ่งของ LED โดยจะมีขั้นตอนย่อยๆ 4 ขั้นตอนคือ 

1. การเลื่อนบิตข้อมูลไปทางซ้าย โดยในภาษาซีจะใช้การกระทำ <<  ไปเป็นจำนวน 1 บิต
1. การเก็บบิตที่ล้นไว้ในตัวแปรชั่วคราว (x) เนื่องจาก LED ของเรามีเพียงแค่ 4 ดวง การเลื่อนไปทางซ้ายแต่ละครั้ง จะทำให้บิตข้อมูลเกิดการล้น ทำให้เมื่อนำไปแสดงผลบน LED จะมองไม่เห็น (เรียกว่า shift หาย) ดังนั้น  เราต้องเก็บเอาบิตที่ 4 ของตัวแปร iLed มาไว้ในตัวแปร x โดยใช้คำสั่ง mask bit เพื่อเลือกเอาเฉพาะบิตที่ 4
1. คำสั่ง >> เพื่อเลื่อนบิตที่ได้มาจาก (2) ให้ไปอยู่ในตำแหน่งบิตที่ 0
1. นำบิตในตำแหน่งที่ 0 ของ x ไปใส่ใน iLed เพื่อให้เกิดการหมุนของข้อมูล   

เมื่อทำการหมุนข้อมูลแล้ว ก็ต้องนำไปแสดงที่ LED โดยคำสั่ง ```Update``` ซึ่งก็เป็น function ในคลาสเดียวกัน เขียนเป็นโค้ดได้ดังนี้
### RotateLeft
```cpp
void LED_RUN::RotateLeft(void)
{
  iLed <<= 1;
  char  x =  (iLed &  16) >>4;
  iLed |= x;
  Update();
}
```
### RotateRight() : การหมุน LED ไปทางขวา 
ในทำนองเดียวกับการหมุนไปทางซ้าย เราต้องมีตัวแปรเพื่อเก็บค่าบิตที่จะล้นออกมาจากตัวแปร iLed มีลำดับขั้นตอนดังรูป

<p align = "center">
<img src = "https://github.com/EmbeddedSystemClass/Digital-Output/blob/master/imgs/RotateRight.png">
</p> 


เมื่อ จะหมุนไปทางขวา สิ่งแรกที่จะเกิดขึ้นก็คือ ข้อมูลจะถูก shift หายไปทางบิต 0 ดังนั้น ก่อนที่มันจะหายไป เราก็ต้องเก็บรักษาไว้ก่อน โดยนำไปไว้ที่ตัวแปร x ตามขั้นตอนที่ (1)
จากนั้นให้ทำการเลื่อนไปทางขวา 1 ครั้ง ตาม (2) แล้วจึงนำค่าที่เก็บรักษาไว้ใน x เลื่อนไปทางซ้ายจำนวน 3 บิต ดัง (3) แล้วนำข้อมูลกลับไปใส่ใน iLed ดัง (4) จากนั้นก็ส่งไป Update LED
ดัง source code ข้างล่างนี้

### RotateRight
```cpp
void LED_RUN::RotateRight(void)
{
   char x = (iLed & 1);
    iLed >>=1;
  x <<=3;
  iLed |= x;
  Update();
}
```
### Source code ทั้งหมดใน sketch การทดลอง

เมื่อเข้าใจหลักการทำงานพอสมควร ก็ต่อวงจร และนำ source code ต่อไปนี้ลงไปใส่ใน sketch ของ arduino ได้เลยครับ

__source code__
```cpp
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

void LED::Off()
{
  digitalWrite(ledPin, LOW);
}
void LED::Init(int pin)
{
  ledPin = pin;
  pinMode(pin, OUTPUT); // set LED  pin as OUTPUT
}


  LED  led1;
  LED  led2;
  LED  led3;
  LED  led4;


class LED_RUN
{
  public: 
    void Pattern(String p);
    void RotateLeft(void);
    void RotateRight(void);
    void Update();
  private:
    unsigned char  iLed; 
};


void LED_RUN::Pattern(String p) 
{
    iLed = 0;
    char  a = p[0];
    if(a == '1')
      iLed |= 0x08;
    a = p[1];
    if(a == '1')
      iLed |= 0x04;
    a = p[2];
    if(a == '1')
      iLed |= 0x02;
    a = p[3];
    if(a == '1')
      iLed |= 0x01;
}


void LED_RUN::Update()
{
    if(iLed & 0x01)
     led1.On();
    else 
     led1.Off();

    if(iLed & 0x02)
     led2.On();
    else 
     led2.Off();

    if(iLed & 0x04)
     led3.On();
    else 
     led3.Off();
     
    if(iLed & 0x08)
     led4.On();
    else 
     led4.Off();
}


void LED_RUN::RotateLeft(void)
{
  iLed <<= 1;
  char  x =  (iLed &  16) >>4;
  iLed |= x;
  Update();
}

void LED_RUN::RotateRight(void)
{
   char x = (iLed & 1);
    iLed >>=1;
  x <<=3;
  iLed |= x;
  Update();
}


  LED_RUN ledr;



void setup() {
  // put your setup code here, to run once:
  led1.Init(13);
  led2.Init(12);
  led3.Init(11);
  led4.Init(10);
  ledr.Pattern("1000"); 
  ledr.Update();
}

void loop() {
  // put your main code here, to run repeatedly:
  ledr.RotateRight();
  delay(200);
}
```