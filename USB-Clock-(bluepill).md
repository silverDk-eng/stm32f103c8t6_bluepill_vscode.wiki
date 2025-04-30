https://wikidocs.net/160242
-> 해당 웹페이지에서 USB CDC 적용함. 
-> 좀 더 다른 방식으로 정확히 테스트 할 필요가 있다. 
1. Beginning STM32 Developing with FreeRTOS 에서 libopenCM3 로 테스트를 해보고 싶은데. 
2. User manual - STM32 USB-FS-Device development kit 데모로 테스트 하려면 어떻게 해야하지?

![image](https://github.com/user-attachments/assets/4a5c8430-044c-4b59-8c91-455bb4eae8b7)

**SYSCLK and USB**
If you’re not using USB, you can ignore this issue. But when USB support is required,
your choices are limited, as outlined in Table 15-5. The USB prescaler must be set so that
the USBCLK is 48 MHz.

![image](https://github.com/user-attachments/assets/c62b2b2d-f6d1-4096-91d2-311cb0937e38)

Starting from SYSCLK, Figure 15-3 illustrates why this is called a clock tree. From the
SYSCLK signal, many other clocks are derived from configured divisors and enables.

![image](https://github.com/user-attachments/assets/9b9e4d90-9bf4-4d5d-ab5b-6e6d8bfc5ae1)

< BluePill OSC IN (2 source available)>
![image](https://github.com/user-attachments/assets/9fb07131-e569-4fa0-b0ef-2f75ddee4735)

![image](https://github.com/user-attachments/assets/f63c8541-4be4-4805-9a29-7a30167eb6ab)

![image](https://github.com/user-attachments/assets/47a7b0e3-ae32-4423-98c1-90ac6873dda3)


< Clock issue > 
![image](https://github.com/user-attachments/assets/313f6cf2-8d84-4d3e-9e8b-1fceedfede9b)

< Auto Resolve 로 해결 >
![image](https://github.com/user-attachments/assets/1d68774b-db0d-48b9-bcb7-865cc4373b71)

< USB FS 설정 + CDC - Virtual Port Com >
![image](https://github.com/user-attachments/assets/8ce60700-5499-4c29-a3b3-7c2f04d033af)
![image](https://github.com/user-attachments/assets/d54de2e8-27e1-4b6f-bc5a-f0c670bccc89)
![image](https://github.com/user-attachments/assets/b74ea01e-2bcb-4321-9591-d2260be43650)


