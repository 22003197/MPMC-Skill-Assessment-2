## SKILL ASSESSMENT - 2
# Write an assembly language program in 8051 to generate a 250 ms delay using Timer 1 in Mode 1 and blink an LED connected to Port 0.5 continuously.

# NAME : SHRUTHI S
# REG NO : 212222220044

# AIM :
To write an assembly language program for the 8051 microcontroller to generate a 250 ms delay using Timer 1 in Mode 1 and blink an LED connected to Port 0.5 continuously.

# APPARATUS REQUIRED :
    Keil µVision IDE
    LAPTOP

# ALGORITHM :
STEP 1 : Start the program.
STEP 2 : Configure Timer 1 in Mode 1 (16-bit timer mode).
STEP 3 : Initialize the LED by clearing P0.5 (turn ON LED initially).
STEP 4 : Start Timer 1 to generate a delay of 250 ms.
STEP 5 : After the delay, toggle (complement) P0.5 to change LED state.
STEP 6 : Repeat the process continuously to blink the LED.

# PROGRAM :

```
        ORG 0000H

MAIN:   MOV TMOD, #10H        ; Timer1 Mode1 (16-bit)
        SETB P0.5             ; Turn LED OFF initially (assuming active low)

REPEAT: ACALL DELAY_250MS     ; Call delay subroutine
        CPL P0.5              ; Toggle LED
        SJMP REPEAT           ; Repeat forever
DELAY_250MS:
        MOV TH1, #0A6H        ; Load high byte
        MOV TL1, #00H         ; Load low byte
        SETB TR1              ; Start Timer 1

WAIT1:  JNB TF1, WAIT1        ; Wait till overflow (TF1=1)
        CLR TR1               ; Stop timer
        CLR TF1               ; Clear overflow flag
        RET                   ; Return to main
```

# OUTPUT :

<img width="937" height="594" alt="Screenshot 2025-11-12 140332" src="https://github.com/user-attachments/assets/4cd9cf38-8104-4522-985d-9d6c6c0d679e" />

# RESULT : 

The assembly program successfully generates a 250 ms delay using Timer 1 (Mode 1) and continuously blinks an LED connected to Port 0.5.
The toggling of P0.5 can be observed in Keil’s Parallel Port 0 window as alternating 0 and 1 states.

        END
