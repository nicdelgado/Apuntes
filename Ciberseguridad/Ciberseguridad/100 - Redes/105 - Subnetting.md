[[redes]] [[subnetting]] [[IP]]
### ¿Qué es una mascara de red?
Es una valor de 32 bits en IPv4 que divide una dirección IP en dos partes: **la porción de red (que identifica la red o subred) y la porción de host (que identifica cada dispositivo dentro de esa red)**.
> El subnetting como tal, consiste en dividir una red grande en otras subredes mas pequeñas, esto se debe realizar con mucho cuidado para no desaprovechar direcciones IPv4.

![[Pasted image 20261128091651.png]]
Al final todo esto que vemos acá son bits, así que para poder representarlos vamos a crear un Excel  que va a contener lo siguiente:
![[Pasted image 20261128092531.png]]
Como vemos, todos estos son bits, del 128 hasta el 1, *ya que son 4 pares de 8 bits los que conforman una dirección IPv4*, y al tener todos estos pares "encendidos", es decir, con un 1 en lugar de un 0, **la suma de estos nos va a dar 255**, esto nos dice que en la mascara de red que vemos en la foto, en binario sería: *11111111.11111111.11111111.00000000*, los tres primeros pares están encendidos y el ultimo par esta totalmente apagado.
**¿Por qué se inicia en 128?** - Es porque el primer bit de la izquierda es igual a 128, es decir, *10000000* es igual a 128 y el segundo bit es el primero dividido en 2, es decir, *01000000* es 64, y así sucesivamente hasta llegar a 1 *(00000001)*.
![[Pasted image 20261128094403.png]]
Como vemos, de aquí es de donde sale la dirección de **255.255.255.0** que vemos en la mascara de red.
#### CIDR y Total Hosts
- El CIDR es un método para asignar direcciones IP y enrutar redes. Este reemplazo el método de usar clases (A, B y C) para usar la direcciones IP con mayor flexibilidad y reducir el desperdicio. Su notación es **escribir una dirección IP seguida de una barra (/) y un número (longitud del prefijo)**, por ejemplo: `192.168.1.0/24`.
- Para saber el total de hosts que se pueden asignar en nuestra red tenemos que saber cual es la mascara de red.
Para calcular el CIDR tenemos que contar todas las posiciones que veamos en las que haya un 1 que es la parte que corresponde a la red, y para saber el total de hosts lo que tenemos que hacer es elevar a 2^n, donde n son la cantidad de posiciones en donde haya un 0.
![[Pasted image 20261129001606.png]]
Como vemos en este caso, con el CIDR de /24 se pueden asignar un total de 256 hosts en total.
#### Clases de direcciones IP.
- Las redes de **clase A** usan una máscara de subred predeterminada de **255.0.0.0** y tienen de **0** a **127** como su **primer octeto**. La dirección **10.52.36.11**, por ejemplo, es una dirección de **clase A**. Su primer octeto es **10**, que está entre **1** y **126**, ambos incluidos.
- Las redes de **clase B** usan una máscara de subred predeterminada de **255.255.0.0** y tienen de **128** a **191** como su **primer octeto**. La dirección **172.16.52.63**, por ejemplo, es una dirección de **clase B**. Su primer octeto es **172**, que está entre **128** y **191**, ambos inclusive.
- Las redes de **clase C** usan una máscara de subred predeterminada de **255.255.255.0** y tienen de **192** a **223** como su **primer octeto**. La dirección **192.168.123.132**, por ejemplo, es una dirección de **clase C**. Su primer octeto es **192**, que está entre **192** y **223**, ambos incluidos.
![[Pasted image 20261129004231.png]]
En esta tabla podemos identificar los tipos de direcciones IP en base a su mascara de red y también la cantidad de hosts que podemos tener en cada una de manera mas fácil.
#### Network ID y Broadcast Address
Al nosotros querer trabajar con direcciones IP tenemos que tener en cuenta la *Network ID y la Broadcast Address*:
- **Network ID:** Hace referencia a la primera dirección IP que podemos asignar, es la que identifica a la red en si.
- **Broadcast Address:** Es la última dirección IP que podemos asignar, y sirve para enviar un paquete a todos los dispositivos conectados a ella.
Por tanto a la cantidad de hosts a repartir siempre les vamos a tener que restar dos, por estas direcciones IP.

---------------------------------
**Cálculo del Network ID:**

Para calcular el **Network ID**, lo que debemos hacer es aplicar la máscara de red a la dirección IP de la red. En este caso, la máscara de red es **255.255.255.192**, lo que significa que los primeros **26 bits** de la dirección IP pertenecen a la parte de **red**.

Para calcular el **Network ID**, convertimos tanto la dirección IP como la máscara de red en **binario** y luego hacemos una operación "**AND**" lógica entre los dos. La operación "**AND**" compara los bits correspondientes en ambas direcciones y devuelve un resultado en el que todos los bits coincidentes son iguales a "**1**" y todos los bits no coincidentes son iguales a "**0**".

En este caso, la dirección **IP** es **192.168.1.0** en decimal y se convierte en binario como **11000000.10101000.00000001.00000000**. La máscara de red es **255.255.255.192** en decimal y se convierte en binario como **11111111.11111111.11111111.11000000**.

Luego, aplicamos la operación "**AND**" entre estos dos valores binarios bit a bit. Los bits correspondientes en ambos valores se comparan de la siguiente manera:

![](https://hack4u.io/files/bitsAND.png)

El resultado final es el **Network ID**, que es **192.168.1.0**. Este es el identificador único de la subred a la que pertenecen los hosts.

----
**Cálculo de la Broadcast Address:**

La **Broadcast Address** es la dirección de red que se utiliza para enviar paquetes a **todos los hosts de la subred**. Para calcularla, necesitamos saber el **Network ID** y la **cantidad de hosts** disponibles en la subred.

En el ejemplo que estamos trabajando, ya hemos calculado el **Network ID** como **192.168.1.0**. La cantidad de hosts disponibles se calcula como **2^(n) - 2**, donde **n** es la cantidad de bits utilizados para representar la parte de host en la máscara de red. En este caso, **n** es igual a **6**, ya que hay **6** bits disponibles para la parte de **host**.

Para calcular la **Broadcast Address**, debemos asignar todos los bits de la parte del **host** de la dirección IP a "**1**". En este caso, la dirección IP es **192.168.1.0** y se convierte en binario como **11000000.10101000.00000001.00000000**.

Para encontrar la dirección **Broadcast**, llenamos con unos la parte correspondiente a los bits de host, es decir, los últimos **6 bits**:

**11000000.10101000.00000001.00111111** (dirección IP con bits de host asignados a "**1**")

Luego, convertimos este valor binario de regreso a decimal y obtenemos la dirección de Broadcast: **192.168.1.63**. Esta es la dirección a la que se enviarán los paquetes para llegar a todos los hosts de la subred.

-----
#### Ejercicios con Direcciones IP

![[Pasted image 20261129013249.png]]