## 1.- Instalación de Java 8

Descomprima el paquete **jdk-8u181-linux-x64.tar.gz** en la carpeta **/opt** , puede hacerlo de manera gráfica o desde consola con el comando:

```bash
tar -xzf jdk-8u181-linux-x64.tar.gz
```

Ejecute los siguientes comandos para instalar la versión 8 de Java:

```bash
sudo mv jdk1.8.0_181/ /usr/lib/jvm/jdk1.8  
sudo update-alternatives --install /usr/bin/javac javac /usr/lib/jvm/jdk1.8/bin/javac 1
sudo update-alternatives --install /usr/bin/java java /usr/lib/jvm/jdk1.8/bin/java 1
```

Ejecute los siguientes comandos para seleccionar la versión de Java 8 como principal:

```bash
sudo update-alternatives --config javac
sudo update-alternatives --config java
```

![java](https://github.com/vicmtz/AmbienteDesarrollo/blob/master/Img/Captura%20de%20pantalla%20de%202019-05-19%2020-51-23.png?raw=true)

Al finalizar las instalación debe poder ejecutar los siguientes comando en consola y obtener la versión 8 como respuesta:
```bash
java -version  
javac -version
```


## 2.- Instalación y Configuración Tomcat 8

Descomprima el paquete **tomcat8.tar.gz** en la ruta **/opt** con el siguiente comando:
```bash
tar -xzf tomcat8.tar.gz
```

Ingrese a **/opt/tomcat8/conf** y edite el archivo **contex.xml**
```bash
cd /opt/tomcat8/conf
nano contex.xml
```
Localice la etiqueta `<Context> `y agregue las siguientes conexiones después de `<WatchedResource>${catalina.base}/conf/web.xml</WatchedResource>`
```xml
<Resource name="jdbc/principal" auth="Container" type="javax.sql.DataSource"   
     maxActive="50" maxIdle="30" maxWait="10000" 
     username="vmartinez" password="vmartinez" driverClassName="com.mysql.jdbc.Driver" 
           removeAbandoned="true" 
     removeAbandonedTimeout="50" 
     logAbandoned="true" 
     url="jdbc:mysql://54.70.32.21:3306/principal?autoReconnect=true"/>

    <Resource name="jdbc/microfin" auth="Container" type="javax.sql.DataSource"  
     maxActive="50" maxIdle="30" maxWait="10000" 
     username="vmartinez" password="vmartinez" driverClassName="com.mysql.jdbc.Driver" 
           removeAbandoned="true" 
     removeAbandonedTimeout="50" 
     logAbandoned="true" 
     url="jdbc:mysql://54.70.32.21:3306/microfinvm?autoReconnect=true"/>
```

Guarde los cambios

