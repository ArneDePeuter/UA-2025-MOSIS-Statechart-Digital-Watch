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

