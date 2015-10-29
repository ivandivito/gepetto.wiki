Para el uso de registros utilizaremos la convención utilizada en el compilador de C del Atmel Studio descrita en [http://www.atmel.com/images/doc42055.pdf](http://www.atmel.com/images/doc42055.pdf). En resumen, la convención es la siguiente:

* **R0** En el caso de utilizar este registro, debe tenerse en cuenta que puede ser alterado por cualquier subrutina ya que es la salida de ciertas instrucciones especiales, por lo que debe guardarse y restaurarse cada vez que se llama a una subrutina y al comienzo y final de estas.

Ej:
`
    LDI R0, 0x0F
    ----
    PUSH R0
    CALL SUBRUTINA
    POP R0

------

SUBRUTINA:
    PUSH R0

    ------

    POP R0
    RET

`