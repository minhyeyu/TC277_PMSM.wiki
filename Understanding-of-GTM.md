1. What we need to do is feedback the Hall signals to the MCU and generate the corresponding driver signals for AH, AL ... CH and CL.
__홀센서 신호를 받아 6개의 드라이버 신호 (AH, AL, BH, BL, CH, CL)를 받는 코드.
2. BLDC control and drive overview
 The 3 Hall signals deliver phase position information of the motor. A DPLL (Digital Phase-Locked Loop)
makes the phase position information more precise.
 The speed calculation unit uses the precise phase position information and calculates the rotation speed
of the motor.
 The PI controller, using the calculated speed, controls the pulse width which makes the motor output
speed coincide with the given speed reference.
 The commutation logic module controls the rotor synchronous to the rolling magnet of the stator. The
Inverter is a converter to drive the BLDC motor rotation.

3. The GTM is a very useful module for a motor driver:
The GTM module in AURIX is designed to unload the CPU or a peripheral core from a high interrupt load.
After being initialized by the CPU, most tasks are handled by hardware in the GTM. Its registers all work with
the system clock, but counters can be configured to work with its own clock.
The GTM provides a Clock Management Unit (CMU) to manage clock for each sub-module and provides a
TBU sub-module for time stamp or phase stamp (counting with phase clock) capture.
The TOMs and ATOMs have a lot of counters for PWM generation, while TIMs also provide several counters
for filter, signal characteristic measurement, and time-out detection.
SPE is designed for use as a convenient BLDC driver with input pattern detection and output pattern control.
In a precise driver application, DPLL is used to increase the phase related pulse.

Each channel of TOM offers 2 Counter Compare Units (CCU).
− Each CCU has a compare register (CMx).
− CCU0_CM0 is used to control the period of PWM.
− CCU1_CM1 used to control the duty.

![image1](image/Gtm_SetTomComareValCm1.PNG)@ ifxGtm_regdef.h

``/** \brief  TOM channel objects */`

`typedef volatile struct _Ifx_GTM_TOM_CH`
`{`
    `Ifx_GTM_TOM_CH_CTRL CTRL;               /**< \brief 0, TOM Channel Control Register*/`
    `Ifx_GTM_TOM_CH_SR0 SR0;                 /**< \brief 4, TOM Channel CCU0 Compare Shadow Register */`
    `Ifx_GTM_TOM_CH_SR1 SR1;                 /**< \brief 8, TOM Channel CCU1 Compare Shadow Register */`
    `Ifx_GTM_TOM_CH_CM0 CM0;                 /**< \brief C, TOM Channel CCU0 Compare Register */`
    `Ifx_GTM_TOM_CH_CM1 **CM1**;                 /**< \brief 10, TOM Channel CCU1 Compare Register */`
    `Ifx_GTM_TOM_CH_CN0 CN0;                 /**< \brief 14, TOM Channel CCU0 Counter Register */`
    `Ifx_GTM_TOM_CH_STAT STAT;               /**< \brief 18, TOM Channel Status Register */`
    `Ifx_GTM_TOM_CH_IRQ_NOTIFY IRQ_NOTIFY;   /**< \brief 1C, TOM Channel Interrupt Notification Register */`
    `Ifx_GTM_TOM_CH_IRQ_EN IRQ_EN;           /**< \brief 20, TOM Channel Interrupt Enable Register */`
    `Ifx_GTM_TOM_CH_IRQ_FORCINT IRQ_FORCINT; /**< \brief 24, TOM Channel Software Interrupt Generation Register */`
    `Ifx_GTM_TOM_CH_IRQ_MODE IRQ_MODE;       /**< \brief 28, TOM IRQ Mode Configuration Register */`
    `unsigned char reserved_2C[4];           /**< \brief 2C, \internal Reserved */`
`} Ifx_GTM_TOM_CH;``

