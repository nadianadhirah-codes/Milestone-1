#include "stm32f4xx.h"

void delay_ms(uint32_t ms)
{
volatile uint32_t count = ms * 1600U;

while (count > 0)
{
    count--;
}
}

int main(void)
{
// 1. Enable GPIOA clock
RCC->AHB1ENR |= (1U << 0);

// 2. Configure PA5 as output
GPIOA->MODER &= ~(3U << 10);
GPIOA->MODER |= (1U << 10);

// 3. Configure push-pull output
GPIOA->OTYPER &= ~(1U << 5);

// 4. Disable pull-up and pull-down
GPIOA->PUPDR &= ~(3U << 10);

// 5. Infinite loop
while (1)
{
    // LED ON
    GPIOA->BSRR = (1U << 5);
    delay_ms(500);

    // LED OFF
    GPIOA->BSRR = (1U << 21);
    delay_ms(500);
}
}
