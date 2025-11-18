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

[Statechart at this step](https://deemz.org/public/teaching/mosis25/statebuddy/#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)

![R3](./images/R3.png)

### Explanation

We created a separate region for controlling the chrono. First this controller starts in idle mode, if left button is pressed and we came from the `timeMode` we now enter the active state of the chrono. We always start paused. When pressing the right button now, we start incrementing the chrono every 10 ms. This because the chrono advances time by 1/100 seconds. We can pause again by pressing the bottom right button again. We can go back to idle if top left is pressed again.

### Validation

We validated this requirement visually. 

---

> R4: When in chrono mode, pressing the bottom-left button resets the chronometer to zero.

[Statechart at this step]()

![R4](./images/R4.png)

### Explanation

### MTL Validation

---

> R5: When the chrono is running, the chronometer value is incremented by 1/100 second 100 times per second. The chronometer remains running until it is paused, even if we leave the chrono mode.

[Statechart at this step]()

![R5](./images/R5.png)

### Explanation

### MTL Validation

---

> R6: The current time is incremented (ticks) by 1 second every second, even when we are not displaying the current time, except when we are editing the current time: then the time should not tick.

[Statechart at this step]()

![R6](./images/R6.png)

### Explanation

### MTL Validation

---

> R7: Pressing the bottom-left button when the time is being displayed (not in edit mode) will show the alarm time and toggle the alarm (on/off). Releasing the bottom-left button will show the current time again.

[Statechart at this step]()

![R7](./images/R7.png)

### Explanation

### MTL Validation

---

> R8: If however the bottom-left button is held pressed for 2 seconds, we go into alarm edit mode.

[Statechart at this step]()

![R8](./images/R8.png)

### Explanation

### MTL Validation

---

> R9: Likewise, when displaying the current time (not in edit mode), and pressing and holding the bottom-right button for 2 seconds, we go into time edit mode.

[Statechart at this step]()

![R9](./images/R9.png)

### Explanation

### MTL Validation

---

> R10: In edit mode, pressing the bottom-left button will immediately increment the current selected (blinking) numbers.

[Statechart at this step]()

![R10](./images/R10.png)

### Explanation

### MTL Validation

---

> R11: In edit mode, holding the bottom-left button has the additional effect incrementing the current selected numbers every 100ms.

[Statechart at this step]()

![R11](./images/R11.png)

### Explanation

### MTL Validation

---

> R12: In edit mode, pressing the bottom-right button will select the next numbers (hours -> minutes -> seconds -> hours).

[Statechart at this step]()

![R12](./images/R12.png)

### Explanation

### MTL Validation

---

> R13: Not pressing the bottom left or bottom right buttons in edit mode for 5 seconds, will end the edit mode, and go back to displaying the current time.

[Statechart at this step]()

![R13](./images/R13.png)

### Explanation

### MTL Validation

---

> R14: When the alarm goes off, the light should start blinking, meaning 500 ms on, then 500 ms off, repeatedly. The blinking ends on its own after 4-seconds.

[Statechart at this step]()

![R14](./images/R14.png)

### Explanation

### MTL Validation

---

> R15: During the blinking, a 'beep' must occur every time the screen turns on/off (for a total of 8 beeps if we let the blinking run its entire 4 seconds).

[Statechart at this step]()

![R15](./images/R15.png)

### Explanation

### MTL Validation

---

> R16: If any button is pressed while the alarm is blinking, the blinking ends, and the alarm is turned off as well. (if the blinking ends on its own (after 4 seconds), the alarm remains on)

[Statechart at this step]()

![R16](./images/R16.png)

### Explanation

### MTL Validation


*Generative AI was used for grammar/spelling checking, and also for help with generating MTL queries*