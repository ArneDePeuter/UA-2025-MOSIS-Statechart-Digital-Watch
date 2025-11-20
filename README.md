# Assignment 4

*Authors: Arne De Peuter, Patryk Pilichowski*

---

> R0: You may assume that initially, the plant is displaying the current time, the light is off, the alarm is off, the speaker is not beeping, and we are not in 'edit mode'. The chrono is zero and not running.

[Statechart at this step](https://deemz.org/public/teaching/mosis25/statebuddy/#eJx9Vu9r2zAQ/VeEP2wJpKmdpL/yYTDaUsa2rrQdDEoHqn1JxBwpk+Smacn+9t3ZlmPZTqEU9O690+ndSc5bwDOrzpWUENtganUGgxy6i7VK02A646lBaJVyaYlmgulbsRpmYmjV6hvM7HeVGbhQaxlMH4pgMAhasceBJ7wV88VeZSNYlz4pa9Vyv7oz3k6wt+6ucKP0Kvhzte/EGNl73pbKC713Vl/ZEX3nnF3aRrkmHmowYM8XWklVp9fhgpgIg8FNm+oHCnJKNf7wbHaQl+1eLKEjVw7XM81m7VSIFRSQyWUibJ3hoIIgZNwuewcWpCeYC9nMswMLEpryOeV6WedUWLXZHaR4u4SSjf12uMtG62t4sX6+Cq0yNn1yUNV+N1Q32DgDCXFNXBs2h9cFNAwd/Drcyn+LxfGuDapAJeHOqJzHnUVFsDbKzRI6Qg1ZV+HtSNderfK7Yh277dF5ITdG4N87Wj9uMbZQ66+wMe7RfVUK3YmolwY03soEOxxYanu5/zWnpuOdmAvLU7bmNl7QbOM4Kn1nuQV6m7XKpOVyngKmfngLMoFVBsfh8a6bRHsJppPweDg6GgSbYDqanAyPqCjxCmU0moyHJ0X0tAj+EZJScfy/xcNRaf4Wp0GBEmlmQbPIsEP22w1nc/+jI8ybbzAeh9vtoEoUhbtEh4fsfiEMwz+7AGYs11bIOVspIS1Tsxzlxoi5XAL2iNHtRBD5hiyJFygYMLFcpUAE0vI0zWWxkpa+cqA/GvYEC/4slEZnNfzNhM7pZtguOxyVZUcRGehVHnmVa6Vs2/ZT5+sYE3nqkae2IkbL5+0EpXx01tSPPf21soDn5DY/LHYhzRJI2EqrFQ7YhvWeQYvZhhwhQv6KsqcMB1nWLeiztUDDZlykTMkY2EZlmAQvVS7D2g50Tdrhl2tzMVJbGh6utVr703NCbx21txqP3Xiehtv8EXehqDQwH9uaA+FZI8kkqqY4OiPjvTyTk7Ac/yhv5CN9cfhSyYRKwxWOEd6tTbGQ6OyXi2B6HE3cq1y86e46lz+jEKxuNcE3heECPPTyBeKMuPeax+Dx6bJ76KqW4SG4Yr3GM84OPrHye9pHA5DQYnxgvV/sXwPt90nZu3oIB6MwDB9Zz2Xp9/P3iz9DkldS+sHxdM9QHghtCbf/AcDQckI=)

![R0](./images/R0.png)

### Explanation

We acknowlegde this requirement looking forward to the rest of the implementation.

---

> R1: For as long as the top-right button is pressed, the light should be on, and after the top-right button is released, the light should remain on for 2 seconds.

[Statechart at this step](https://deemz.org/public/teaching/mosis25/statebuddy/#eJx9V11v2zYU/SsGH4YE0ByR+tbDgKHNimJrUyQpMCDIAFaiEiIyaZB04jRwf/tAkZJFUs6j77n38NwPXspvgLRUcXGjsCKgfgOC75jC7KEnEtR3b2BHW1CDHCEQAcW3/5BOabc9qFGWReAV1EV+iICkP4m1Q1giAyCNPFGmGTBrwSE68pUBX5FUQxgskUuYw3gA0qo48nHh0OUBXZKPdNClS5CRhwp0ii4O6VIE1yizgcU683JOk3Vh0NKAy2knMCCGMC0MbZn6pEZoWZ7mSxb4MsOXpWUg0io83ZYqbEtl5RU+HUoHoEo9uvsIKLJXzvzAIXGyV6AGFxcrwbkKS1yONUzQOjvMZGWZE91wpgTveyLCrkNTMxgnDkHuEvS8eQrPh6Y+sKrmsal7eE8fHtV7Eko7rgjCOQ1EDo2izRNlD6GI3E5nVbg1SJMFGZyF/UfQNCxxz4/LYzzuFBErKFcXq/8oa27phgQ8WQXXYzeQIyR1hNC2D4NLuxuSxGlDOquB4ttrncM3QaQkrZYy5HS1kFKM8kW6IqS7Jj3BkrQLdcntGoGlMxrQrwsa6mIqfNV1AVNVmTlJS3fGkpPJLVzSEtqd5ohJ84Umd5ThfiVJw1krF/JCpbnvRXLQdw8LwV+cyxfrOkmFxdTbvBiXWRInhwgQfXsNNJa6iN35Q5lHklpPlOQOwzTBRezE+yJganTnroCxTW5xk9iLLgp7y7LUCS9jaLepc3oKvfhqzB9VTjyEib0+iXN90tKXj3JoK1W4DChP7QJ2GSqfAWa2c5XLUNrKaOb5gKGAoLQnZbGXhH2CB4b7CLQUb4bpqe/uI/BIpeLi1fxgZK8+fwR1rp8NSXrSKMqZxvS6f+Qvf5NXCWoldiQCPznfgBpGgDJJhPrCW6KnXQ+scf6LsvaabHvcEFB3uJckAh1l7a2ZaRABYdCjQYcNnx+3ghyDtPUz2+7U5TNhahJgzIoIhvsQudqpxYhvPWZqbvjAGTOJun6Cb4lQlDjWyz1pdtr3VgxpGWSrOb/ijS5ASx+owv3qBavmEVhMnyF1Q4Zf6x1d24v7he8k+chfdJENeLzUR+w+cgKHdXIq0gPnoT+4UnxzOnoRDwlO6l6CPekT+H17KuPv29P5BlEO9F6ubuQC+k6eS7GeXNmsBZFEfXgUnPG5+9xsHFsqtz1+DV1dwDiP7+DMbTQ5bMO7HXIN5jlT14VUXWddCGsvW6rmHqPJOFDWhLKPRuP0gzxQ5vMcjcZJEvVnj8Vm7jPZpsNuZjtoft7RPrLp31+HPTLnm6wTo1+n0TS133+u6zsgm9mwjfZ5gB6GBf+5OeCfPk78AyZgCsFjoQY/PJbIgLNR9iUsQF7YkvAQWTorkL+ELZx2Is6BxjEi7r3Tv/VDhHeK26U9LeDZsr4Dn1Zn/hfl73/Ybzh2DiLtEHj8tjr7d/XLs56f68izT3dxhOI4vl+djSzn51ombhR9JvapeAV1HAGJn0k7vA72hdVybxr9B8F50IZ3aPaKHP4HUFPlqg==)

![R1](./images/R1.png)

### Explanation

We structured the controller inside a dedicated parent state. This allows us to define several orthogonal regions, each hosting its own subcontroller.

For this requirement, the behavior is as follows:
* The light controller starts in the idle state.
* When the top‑right button is pressed while idle, the light switches on.
* When the button is released while the light is on, the system moves to an intermediate timer state.
* After 2 seconds in this timer state, the light turns off.
* If the button is pressed again before the 2 seconds expire, the system returns to the light‑on state.


### MTL Validation

We wrote following properties, and they all satisfy.

* While button is pressed, light is on 
    * `G ( topRightPressed -> lightOn )`
* Every time the top-right button is released, the light must stay continuously on for at least 2 seconds after that release.
    * `G ((topRightPressed & (X ~topRightPressed)) -> (G[0,2000] (lightOn)))`

---

> R2: When displaying the time, or displaying the chrono, pressing the top-left button toggles between time and chrono mode.


[Statechart at this step](https://deemz.org/public/teaching/mosis25/statebuddy/#eJydmFmL3DgQgP+K0UOYAW9Hh3W4HxaWZBLCbg4yEwgMs+DY6hkRt93Y6jkyzP72RZZ8yLIbdh9dx6dSqVSl7mcgC6Xr5lJnWoLtM2jqY6Wz6raULdheP4OjKsAWMIxBDHR9+EvutDF7BFtMkxg8gS2HLzFo1S/p5CgVaAMZpp1WULphgtOXGPxUlWFlVQFe4pEsAjInaeeLBPbRDMFOkaR85NXNFEd5gEMJh46XbCDkAmHqc2kqOgMK0RoXs4BLWB8m8nEE406BOV7DMRiGKWjq3MhymMhlHGG4mk4aphNRKhwYrYGJBSO+CoZhAhKMNu6YMeebOTQhG+6KwCqXwQSFEaOEW6xI5lCbWiHWeWSBRy2PJiII0kW4XqBpWKCpC4/PcdieUJrMcDcx0PJRe3cKdRuXjxpswevXUVPXOkyx6HNI8Ia+TA+aet55XemmLkvZhHWKbM4QJB6A+YCyzn+G6yNXGWk69U38xUt1e6ffrEcg3L3FCE0pzE/Avi7k5YPS+d0CAlHXFDDiQxFPWenIcp5fGtm2sghR3KUUC7qBOCGQJIRhnnrpYcQLTqu9/FgXMqSx/ran5AQN+8m+a+qqXualA4+v8xCeRZf/VNVteHxsZHnpSkh4gJ8rOwWCiDCy5U7844NiZGQ7LZsItdHr6G9V5VdqH3JoijZ9LWMvOckIkpVungwlKlR7KLOnN12qFtJEXFA4WU9TknjbVEUZhiWoC4r4rtgrqK8mQ66iTHguY2FcELMlHKMn9riYLsSIbduE4fUdcvgf6l7YaiD8BDDh4b6/ylJmi0jM3ERGwustaF4auCsNV2i73ULeILIk4XUaSlaPYaHNC8dIvWgSFhb7O1Vl5aXM66poF7aF3YOAkxfTu7OmqR+85g1NmlqdNUN1M94PQwLJSwyk6f5W1ZcEh/4txHQGSZwlJswjDPeYQ89/HgRKbNzMD6A/JeGdNIEzb+7eSZgmnrtwR4OFt3qCZv5pv3+cev4I9XeVeA0kEfPwMUMuU9wnYJa4Ae4T0jkBubcOTX2CcJkx5Gl54QAg3EoUzjYx3B6PwNicwGG6MhA8nnCvOZyeaGAsOGHhzpIEw8ujczf0iTg1lYIDoMgFRU/GThkZX5Q+/SYGhcr23b3aXt/E4E61um6e7EclH/WHt2DLzIu7laXMtaorozMPqbv64U/51IKtbo4yBr/qeg+2cCNioKpWNrobmFt7la35O1UVX+WhzHIJtrusbGUMdqoqruxtBzForHYUGLcvZa0HeyPoJt9VI6Un/VAdjvriXlZ6iMmKtWyqrAw1n4960eNLmVV6KnhTV5Xdu2/X1AfZaCU96cWjzI/G9qrp9mk1B8P8lO1NRgp1q3RWRg+Zzu+A05k1WnNi3dfmqDauy32sj618Wz+YvFvl2AFH3U3sOXadd81zppy6/qi1rvfr3ov6ELAa95J6Fvqg/HZY2/G3w/p+Ay9PdWqvvueC9sQ+l3xn4bb5ppGt1O6JNDGfiq2h/5qamPoKa9w/biZmvcijde+WkNWJp6TdLkTtds5EVsVFofTUohdZA1XlYdij0Br9kLeqmnNGoTVqpf6jzJr91GaQDYtdTtrSdL1R3tPM96eusUx5g3QgzvPUi4bjn79sttegzSfF1sunDtOn3sR+Kg74w0NuvsCgGFyyPlGdXdanyConpTwPYUE1c1sKPNQsrRWEv6RbWG3Fz1P1ZST9e2e+zWzKjrp2TXtowJNmfQ3eR2fznwm//d7/sDoHsTEILF5FZ9+jf2bS83Pjefb+GsYYQngTnfWU845zFp25i6aqW1NHURRFrzrMJIHRq+h75Is67vdodLY3KAqpTvH/qF1I5yahWa7VvXRDzbzLY9Bm97Lo5ph7HpjEXubmjwNv9HYT05t396pVP0ppRreZauZB0jR10148HrKqMIfbub/8C+E2ZSQ=)


![R2](./images/R2.png)

### Explanation

We added a mode controller region. This switches between 2 modes. Both mode states react to the same input event `topLeftPressed`. On etry of each state the output event of that regarding state is fired.

### MTL Validation

* Whenever the watch is showing the time, and the top-left button becomes pressed, the watch must switch to displaying the chronometer in the next state.
    * `G( (displayingTime    & ~topLeftPressed & X topLeftPressed) -> X displayingChrono )`
* Whenever the watch is showing the chronometer, and the top-left button becomes pressed, the watch must switch to displaying the time in the next state.
    * `G( (displayingChrono  & ~topLeftPressed & X topLeftPressed) -> X displayingTime )`

---

> R3: When in chrono mode, pressing the bottom-right button toggles the chrono between 'paused' and 'running'.

> R5: When the chrono is running, the chronometer value is incremented by 1/100 second 100 times per second. The chronometer remains running until it is paused, even if we leave the chrono mode.

[Statechart at this step](https://deemz.org/public/teaching/mosis25/statebuddy/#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)

![R3](./images/R3-5.png)

### Explanation

We created a separate region for controlling the chrono. First this controller starts in idle mode, if left button is pressed and we came from the `timeMode` we now enter the active state of the chrono. We always start paused. When pressing the right button now, we start incrementing the chrono every 10 ms. This because the chrono advances time by 1/100 seconds. We can pause again by pressing the bottom right button again. We can go back to idle if top left is pressed again.

### Validation

We validated this requirement visually. The chrono timer increments correctly.

---

> R4: When in chrono mode, pressing the bottom-left button resets the chronometer to zero.

[Statechart at this step](https://deemz.org/public/teaching/mosis25/statebuddy/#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)

![R4](./images/R4.png)

### Explanation

We expanded the chrono controller activate state. So now it has 2 concurrent regions. On every botton left press while in the active mode of the chrono controller, we output a resetChrono event.

### Validation

We validated this requirement visually. The chrono timer resets.

---

> R6: The current time is incremented (ticks) by 1 second every second, even when we are not displaying the current time, except when we are editing the current time: then the time should not tick.

> R9: Likewise, when displaying the current time (not in edit mode), and pressing and holding the bottom-right button for 2 seconds, we go into time edit mode.

> R13: Not pressing the bottom left or bottom right buttons in edit mode for 5 seconds, will end the edit mode, and go back to displaying the current time.

[Statechart at this step](https://deemz.org/public/teaching/mosis25/statebuddy/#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)

![R9](./images/R6-9-13.png)

### Explanation

When the internal event beginEdit is received, we stop the ticking of the clock, when endEdit is received we continue the clock.

When the bottom right button is pressed we go into entrying edit mode state. If we keep holding it for 2 seconds we enter the time edit mode. (if we release too early we go back to timemode). We also fire the internal events. After 5s if we havent pressed bottom right or bottom left we go back to timemode and also fire the internal events.

Now understanding how we can use internal events, we updated how the chrono controller changes from idle to active.

### Validation

We validated this visually. Everything works accordingly.

---
> R7: Pressing the bottom-left button when the time is being displayed (not in edit mode) will show the alarm time and toggle the alarm (on/off). Releasing the bottom-left button will show the current time again.

> R8: If however the bottom-left button is held pressed for 2 seconds, we go into alarm edit mode.

> R10: In edit mode, pressing the bottom-left button will immediately increment the current selected (blinking) numbers.

> R11: In edit mode, holding the bottom-left button has the additional effect incrementing the current selected numbers every 100ms.

> R12: In edit mode, pressing the bottom-right button will select the next numbers (hours -> minutes -> seconds -> hours).

> R14: When the alarm goes off, the light should start blinking, meaning 500 ms on, then 500 ms off, repeatedly. The blinking ends on its own after 4-seconds.

> R15: During the blinking, a 'beep' must occur every time the screen turns on/off (for a total of 8 beeps if we let the blinking run its entire 4 seconds).

> R16: If any button is pressed while the alarm is blinking, the blinking ends, and the alarm is turned off as well. (if the blinking ends on its own (after 4 seconds), the alarm remains on)

[Statechart at this step](https://deemz.org/public/teaching/mosis25/statebuddy/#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)

![R9](./images/final.png)

### Explanation
* R7
  * When the bottom-left button is pressed in this scenario, we are transitioning from state `timeMode` to `Show & toggle alarm` in the region `modeSwitcher`. Releasing this button after holding it for less than 2 seconds transitions back to the `timeMode` state.
  * Upon entry, `Show & toggle alarm` state fires `displayAlarm` event to the plant, but also toggles the boolean variable `alarmMode` and fires event `setAlarm(alarmMode)`
* R8
  * In region `modeSwitcher`, we transition from state `Show & toggle alarm` to `Alarm edit mode`. In the `Edit controller` region, we transition from `Idle` to `Edit mode` which fires a plant event `beginEdit`, which displays the edit screen.
* R10
  * `Alarm edit mode` in `modeSwitcher` region transitions to itself, while in `Edit controller` we get a transition from `Edit mode` to `Increment selection`
  * The state `Increment selection` fires the plant event `incSelection` on entry
* R11
  * As long as we're holding the bottom left button, we remain in `Increment selection` state in the `Edit controller` region. Until the button is released, a self-transition is fired every 100 milliseconds for the state so that the entry event described above is fired.
* R12
  * This is the self-transition in state `Edit mode` with an attached plant event `selectNext`.
* R14
  * When the alarm goes off, `Idle` state transitions to `Alarm` in `Alarm controller` region cause by the `alarm` input event from the plant
  * This `Alarm` state fires internal event `_enterAlarmBlinking` upon entry, which causes the `Alarm blinker controller` region to transition from `Idle` to `Alarm blink`.
  * `Alarm blink` state fires plant event `beep` as well as `lightOn` upon entry. On exit it fires `lightOff`.
  * Afterwards, every 500 milliseconds the `Alarm blinker controller` switches between `Alarm blink` and `Alarm no blink` state. `Alarm no blink` has entry events `beep` and `lightOff`.
  * This happens until either the `after 4s` transition fires from `Alarm` to `Idle` in `Alarm controller`, or any button has been pressed before the 4 seconds which transitions to `Reset` state. The latter state sets alarmMode boolean to false and calls `setsAlarm(false)` and then calls internal event `_resetAlarm` to transition back to `Idle`. Because of this internal event, the whole reset happens in an instant before going to idle.
* R15
  * This has been already described in the previous item. Both states `Alarm blink` and `Alarm no blink` in `Alarm blinker controller` region fire plant event `beep` upon entry.
* R16
  * This has been described in R14 list item.
### MTL Validation
We validated this visually. Everything works accordingly.


*Generative AI was used for grammar/spelling checking, and also for help with generating MTL queries*