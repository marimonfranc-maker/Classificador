Clasificador de Outlook – Centralita de actualizaciones
Este repositorio es la centralita: los Clasificadores instalados en cada ordenador consultan aquí si hay una versión nueva. No contiene el programa para usar a mano ni datos de nadie.

Archivos (los 4 que se suben en cada versión)
Archivo	Para qué sirve
version.txt	Línea 1: número de versión. Línea 2: firma de la versión.
paquete.zip	El programa (el zip instalar_en_cada_ordenador_vX.Y).
paquete.firma	Firma RSA del paquete; los ordenadores la comprueban antes de instalar.
novedades.txt	Texto que ven los usuarios con lo nuevo.
Cómo subir una versión nueva
En tu PC, arrastra instalar_en_cada_ordenador_vX.Y.zip sobre «Firmar paquete» (necesita tu clave_privada.xml).
Sube a este repositorio los 4 archivos que genera, sustituyendo los anteriores.
Comprueba que version.txt muestra la versión nueva.
Seguridad
Nunca subas clave_privada.xml. Solo debe estar en tu PC.
Los equipos solo instalan paquetes con firma válida; sin ella los rechazan.
Versión actual
2.21: red más fiable (reintentos), avisos de error con formato fijo y sin datos personales.
