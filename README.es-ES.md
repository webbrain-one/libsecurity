

![Timeglass Screenshot](/overview.png?raw=true "Timeglass Screenshot")


# libsecurity
Cuando hablamos de seguridad, internet es el verdadero salvaje oeste de hoy en día y los problemas no parecen desaparecer pronto. Hasta que encontremos una forma de crear software de servidor a prueba de balas, necesitaremos un sistema que nos permita reaccionar lo más rápido posible ante la aparición de nuevas vulnerabilidades. 

Tradicionalmente, puede ser muy difícil para un proveedor de software informar a sus consumidores. Especialmente en proyectos de código abierto, el producto a menudo se adquiere (anónimamente) a través de una variedad de canales y contactar al usuario puede resultar directamente imposible. Docker puede ofrecer una solución, ya que, como entorno de ejecución universal, también puede actuar como un canal en tiempo real para recibir y actuar ante nuevas vulnerabilidades.

## ¿Cómo funciona?
Fundamental para el funcionamiento de libsecurity es la participación de dos partes separadas: el proveedor y el consumidor. El proveedor publica nuevas versiones del software y es responsable de corregir las vulnerabilidades y difundir la existencia de dichas vulnerabilidades a los consumidores. 

### El Proveedor
Para esta parte, libsecurity proporciona un contenedor que permite a los proveedores probar determinadas imágenes en busca de la existencia de una vulnerabilidad en cualquiera de las imágenes gestionadas por Docker:

```
docker run -v /var/run/docker.sock:/var/run/docker jerbi/cve-check
```

El contenedor mostrará un mensaje de ejemplo que el proveedor puede difundir a través de cualquier plataforma de mensajería distribuida; en este caso, nos indica que la imagen de Docker "9e1ed860cc088ae4b68ce28fb8888739652729e1107054f58dff90979f7dc935" es vulnerable a "CVE-2014-6271": la infame vulnerabilidad Shellshock:

```
CVE-2014-6271 in 9e1ed860cc088ae4b68ce28fb8888739652729e1107054f58dff90979f7dc935
```

El proveedor es responsable de difundirlo a través de una plataforma de mensajería; esta demostración usa Twitter, pero uno podría imaginar canales más seguros como bots de IRC o Docker Hub.

![Timeglass Screenshot](/screenshot.png?raw=true "Timeglass Screenshot")

### El Consumidor
El consumidor, por su parte, debe ejecutar un contenedor que monitorea ciertos feeds de Twitter en busca de nuevas vulnerabilidades. El consumidor puede decidir a qué usuario de Twitter seguir. Por ejemplo, dentro de una red corporativa, podría ser recomendable observar el feed de Twitter del departamento de seguridad (advanderveer).

```
docker run -it -v /var/run/docker.sock:/var/run/docker.sock advanderveer/docksec --twitter_user=advanderveer
```

Cada vez que se difunda un mensaje como _"CVE-2014-6271 in 9e1ed860cc088ae4b68ce28fb8888739652729e1107054f58dff90979f7dc935"_ por la red y sea capturado por el contenedor anterior, este actuará de varias maneras:

1. Validará si alguna de las imágenes gestionadas por el daemon incluye el ID de imagen vulnerable difundido (por ejemplo, 9e1ed...)
2. Si alguna imagen o contenedor es vulnerable, responderá en Twitter indicando que es vulnerable
3. El propietario de la cuenta de Twitter puede responderle con "use latest" para pedirle al Daemon que corrija el problema por sí mismo
2. Cuando se le solicite, descargará la última versión; si alguno de los contenedores en ejecución es vulnerable, reiniciará cada contenedor con las imágenes más recientes. 

### Colaboradores

- [Amir Jerbi](https://github.com/jerbia)
- [Daniel Sachse](https://github.com/w0mbat)
- [Greg Deed](https://github.com/tegbiz)
- [Peter Rossbach](https://github.com/rossbachp)
- [Meir Wahnon](https://github.com/meirwah)
- [Ad van der Veer](https://github.com/advanderveer)
