# toString()

El método toString() nos permite mostrar la información completa de un objeto, es decir, el valor de sus atributos.

Este método también se hereda de java.lang.Object, por lo que deberemos sobrescribir este método. Esta es su definición:

public String toString (){
        String mensaje="El empleado se llama "+nombre+" "+apellido+" con "+edad+" años " +
                "y un salario de "+salario;
        return mensaje;
    }
El mensaje puede ser como nosotros queramos.