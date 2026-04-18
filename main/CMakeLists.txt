idf_component_register(SRCS "led_blink.c" "main.c"
                    PRIV_REQUIRES driver
                    INCLUDE_DIRS "."
                    REQUIRES ADC_pot
                    )
