## Instalación de Java 8

Descomprima el paquete **jdk-8u181-linux-x64.tar.gz** en la carpeta **/opt** , puede hacerlo de manera gráfica o desde consola con el comando:

```bash
tar -xzf jdk-8u181-linux-x64.tar.gz
```

Ejecute los siguientes comandos para instalar la versión 8 de Java:

```javascript
sudo mv jdk1.8.0_181/ /usr/lib/jvm/jdk1.8  
sudo update-alternatives --install /usr/bin/javac javac /usr/lib/jvm/jdk1.8/bin/javac 1
sudo update-alternatives --install /usr/bin/java java /usr/lib/jvm/jdk1.8/bin/java 1
```

Ejecute los siguientes comandos para seleccionar la versión de Java 8 como principal:

```sql
sudo update-alternatives --config javac
sudo update-alternatives --config java
```

![java](https://github.com/vicmtz/AmbienteDesarrollo/blob/master/Img/Captura%20de%20pantalla%20de%202019-05-19%2020-51-23.png?raw=true)

Al finalizar las instalación debe poder ejecutar los siguientes comando en consola y obtener la versión 8 como respuesta:
`java -version`  
`javac -version`  
 