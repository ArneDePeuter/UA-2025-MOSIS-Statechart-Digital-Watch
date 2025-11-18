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


[Statechart at this step](https://deemz.org/public/teaching/mosis25/statebuddy/#eJyVmN2K3DYUgF/F6KLsgjvRj/VjXxRKkobQJhuSDQSWLTi2ZtfEYw+2JrubMLnum/S9+iRFluyRLHsgl3N+Ph2dc3Qkz3cgy0q13QeVKwmy76BrD43Km7ta9iC7+Q4OVQkywDAGMVDt/i+5VdrsEWSYkhg8gYzzYwz66pu0cpRCbhQYHWPwpWo0IW9KcIxPPBHwOEkHNySwD2QIDook5Sde27k4ygMcSji0vGQDIRcIU59LUzEYUIjWuJgFXMLGMJGPIxgPCszxGo7BMExBU+tGlsNENDELYriaThqmE1EqLBitgU0BEeKrYBgmIMFog6lF880cmpANN1phlMtggsKIUWIaB4tkDjWpFWKdRxZ41PBoIoIgbYTrDZqGDZra8Pgch02F0mSGu42Bko/KO0lo2Lh8VCADz55FXduqMMVizCHBG3p0C00976JtVNfWtezCPkUmZwgSD8B8QN0WX8L1ke2MNHV9E3/xurq7V+dCEPbgYoRcDPMzsGtLGfUPlSruFxiI2rGAEZ/a2IWlJ5j1fNfJvpdliOI2qVjQDcQJgSQhDPPUSxDDfoLuu7ZphyBDIEOm8Dg9A0Q+UFXFl6q5C3PO7PhIuV9yRmb+O7kSTkoMgkC8Hk5CForYNiENI9PuxK8eFCf/fKtkF6E+ehb9XTXFdbULo6Ip2oy9jL1AEi+QqqxDZ0GtK/H3gL2iv9d7sFXXoQx7ulrYEsRsCcecSGSjuicNicqq39f50/OhARZqT8bQ2JlmomfIi+lCKbExsmSdy+FPdL2wXcHPdQUPM/pe1jJfRGJmb2QkvNmC5q2Bh9YwTXa13S5UBCJDEt6koWS1wAtjXlhG6kWTsIVG31ZNXke9LNqm7Bc2hu2TgJOjnt5517UP3viGOlG9yrupvxkfr0MCyTEGUs9/oxrbjUP/SGM6gyTWEhPmEaahwKHnPw8CJSZu5gcw1kl4tSZw5s3tSwnTxHMXtjhYeKsnaOafjvvHqeePELEjhHgjJBHz8DFDNlPcJ2CW2CvcJ6RzArKvHZr6BGEzo8lug+EAIOxKFM42MZ0fj8DYnMChvalSMjtoHk/Q8dI4c8BZUGFha0mCy8ujc3vtEzEPwqUHBaDjTUbPxk4ZOb0pffptDMoq3w3nKru5jcF91au2ezI/GvmoXr8AGeMoBr2sZaGqttE6/ZS6bx/+lE89yFR3kDH41rY7kKEYVE0vO/VGX3aZOcrG+I+qKd/LfZ0XEmTbvO5lDLZVU16b0w5i0BntSaDdho+c606enLT0dbM/qJdfZaOmAIxYya7J61BzdVCLHu/qvFGu4HnbNGajvl3X7mWnKulJXz7K4qBtr7thW0az18y3+U4noKzuKpXX0UOuintgdXqNXpdn+LU5VBs70t60h16+aB90ko3yNO5OutvYcxwG7ZrnTOm6fm6Vanfr3ov6ELAa95J6Fvqk/Lhf2/HH/fp+Ay9PdW6vvueC9sw+l3xn4fbFppO9VPYd4pi7YmPoP1kcU19hjMdXkmM2ijza8EwJWYPYJW23IWq7tSayKV+WlXItRpExqJoiDPskNEaf5V3VzDknoTHqpfq9zrudazPJpsU+ODPIXe8kH2n699thjri8SToR53kaRVP55w+Z7Ab0hdNso9x1cF92jr0rDvjTu22+wKSYXPIxUYNdPqbIKJ1WnoewoJq5LQUeapbWCsJf0i2stuLnqcY2kv6507/1RZQfVGuH9jSAnWF9A15FF/PvjV9/s8/b5hLE2iCw+CW6+BT9mEkvL7XnxasbGGMI4W10MVIuLSe6+OFXOvrvn3+jT9GCUH8T6ltyYH6y36xaEP086+RsaSM8utTpywtVfZX2CnsCGYxBn3+V5XBr2Ztfp/FDof8U8C7a4X50brfj/y2ZSmA=)


![R1](./images/R2.png)

### Explanation

We added a mode controller region. This switches between 2 modes. Both mode states react to the same input event `topLeftPressed`. On etry of each state the output event of that regarding state is fired.

### MTL Validation

* Pressing top-left toggles from time → chrono
    * `G ( (~topLeftPressed ∧ X topLeftPressed ∧ timeMode) -> X chronoMode )`
* Pressing top-left toggles from chrono → time
    * `G ( (~topLeftPressed ∧ X topLeftPressed ∧ chronoMode) -> X timeMode )`

---

> R3: When in chrono mode, pressing the bottom-right button toggles the chrono between 'paused' and 'running'.

[Statechart at this step]()

![R3](./images/R3.png)

### Explanation

### MTL Validation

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

