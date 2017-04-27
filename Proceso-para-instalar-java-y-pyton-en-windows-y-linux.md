# Proceso para instalar java y pyton en windows y linux 
## Proceso para instalar java en windows. 
### Se recomienda, antes de proceder con la instalación en línea, desactivar el cortafuegos de Internet. En algunos casos, la configuración del cortafuegos predeterminado se establece para rechazar todas las instalaciones automáticas o en línea, como la instalación en línea de Java. Si el cortafuegos no se configura correctamente, podría impedir la operación de descarga/instalación de Java en determinadas circunstancias. Consulte las instrucciones del manual específico del cortafuegos de Internet para desactivarlo.
* Vaya a la página de descarga del manual.
* Aparecerá el cuadro de diálogo Descarga de archivos y le pedirá que ejecute o guarde el archivo descargado 
* Para ejecutar el instalador, haga clic en Ejecutar.
* Para guardar el archivo y ejecutarlo más tarde, haga clic en Guardar. 
Seleccione la ubicación de la carpeta y guarde el archivo en el sistema local. 
Sugerencia: guarde el archivo en una ubicación conocida de su equipo; por ejemplo, en el escritorio.
Haga doble clic en el archivo guardado para iniciar el proceso de instalación.
* Se iniciará el proceso de instalación. Haga clic en el botón Instalar para aceptar los términos de la licencia y continuar con la instalación. 
* Oracle colabora con empresas que ofrecen distintos productos. Es posible que el instalador le ofrezca la opción de instalar estos programas como parte de la instalación de Java. Una vez seleccionados los programas que desee, haga clic en el botón Siguiente para proseguir con el proceso de instalación.
* Se abrirán varios cuadros de diálogo con información para completar las últimas etapas del proceso de instalación; haga clic en Cerrar en el último cuadro de diálogo. Con esta acción se completará el proceso de instalación de Java. 

## Proceso para instalar java en linux.
* Vaya a http://java.com/es y haga clic en el botón Descargar
* Hay dos tipos de paquetes de instalación.
  * Java en plataformas Linux
Este procedimiento instala Java Runtime Environment (JRE) en plataformas Linux de 32 bits, usando un archivo binario de almacenamiento (.tar.gz) que puede instalar cualquiera (no solo los usuarios raíz) en cualquier ubicación en la que pueda escribir. Sin embargo, sólo el usuario raíz puede instalar Java en la ubicación del sistema. 
  * Java en plataformas Linux basadas en RPM
Este procedimiento instala Java Runtime Environment (JRE) para plataformas Linux basadas en RPM de 32 bits, como Red Hat y SuSE, mediante un archivo binario RPM (.rpm) en la ubicación del sistema. Debe ser un usuario raíz para realizar esta instalación. 
Descargue el paquete que mejor se ajuste a sus necesidades. Puede descargar el archivo en cualquier directorio del sistema.
* Debe aceptar el acuerdo de licencia para poder descargar el archivo.
* Descargue y compruebe el tamaño del archivo de descarga para asegurarse de que ha descargado el paquete de software completo y que éste no está dañado. Antes de descargar el archivo, consulte su tamaño en bytes indicado en la página de descarga del sitio web. Una vez terminada la descarga, compare ese tamaño con el del archivo descargado para asegurarse de que son iguales.

## Proceso para instalar pyton en windows
### Descarguemos desde python.org/releases la versión ‘Windows X86-64 MSI Installer’ (Última versión estable de Python 2 para Windows hasta la fecha del tutorial). Una vez descargado, hacemos doble-click en el instalador y aceptamos todas la condiciones del instalador, no hay que preocuparnos por configuraciones avanzadas, el instalador es sencillo de usar. Una vez finalizada la instalación, ya deberíamos tener Python corriendo en nuestro sistema.

## Proceso para instalar pyton en linux 
### Si se encuentran en una distribución basada en Debian y quieren instalar una versión de Python distinta a la que viene con el Sistema Operativo. Existe un PPA (Paquete Personal de Archivo) que nos facilita la tarea de instalación.
* $ sudo add-apt-repository ppa:fkrull/deadsnakes
* $ sudo apt-get update
* $ sudo apt-get install python2.7
### Si todo funcionó exitosamente deberíamos tener la ultima versión de Python 2.7 corriendo en el sistema.







