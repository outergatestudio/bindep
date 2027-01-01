# `outergate/bindep`

![Versión 1.0.0](https://img.shields.io/badge/versi%C3%B3n-1.0.0-blue)
![PHP 8.2 o superior](https://img.shields.io/badge/PHP-8.2%2B-777BB4?logo=php&logoColor=white)
![Composer metapaquete](https://img.shields.io/badge/Composer-metapaquete-885630?logo=composer&logoColor=white)

**`outergate/bindep`** centraliza las dependencias base de Composer utilizadas en proyectos desarrollados con OG Framework.

Es un metapaquete de Composer: no contiene código de aplicación. Su función es declarar los requisitos compartidos del framework para que cada proyecto pueda instalarlos y actualizarlos con Composer.

## Dependencias

| Paquete | Función |
| --- | --- |
| `php` | Requiere PHP 8.2 o superior. |
| `vlucas/phpdotenv` | Carga las variables de entorno definidas en el archivo `.env` de cada proyecto. |
| `aws/aws-sdk-php` | Permite acceder a servicios de AWS utilizados por funcionalidades del framework. |
| `guzzlehttp/guzzle` | Funciona como cliente HTTP alternativo cuando los métodos internos basados en cURL del framework no están disponibles o no resultan adecuados. Esto amplía la compatibilidad con distintos entornos de servidor. |
| `ext-gd` | Proporciona soporte para el procesamiento de imágenes en PHP. |
| `phpmailer/phpmailer` | Se incluye para estandarizar y agilizar las funcionalidades de envío de correo que se agreguen a proyectos OG Framework. |
| `phpoffice/phpspreadsheet` | Se incluye para estandarizar y agilizar las funcionalidades de manejo de hojas de cálculo que se agreguen a proyectos OG Framework. |

`phpdotenv` y `aws-sdk-php` son dependencias centrales. PHPMailer y PhpSpreadsheet se incluyen para compartir una base común cuando un proyecto incorpora esas funcionalidades; cada proyecto puede no utilizarlas.

## Instalación

Agregá el paquete a las dependencias Composer del proyecto:

```bash
composer require outergate/bindep:^1.0
```

Para resolverlo, el paquete debe estar publicado en Packagist o configurado como repositorio VCS en el `composer.json` del proyecto.

## Actualización

Cada proyecto conserva su propio `composer.lock`, que registra las versiones exactas de las dependencias instaladas. Para actualizar este paquete y resolver también sus dependencias:

```bash
composer update outergate/bindep -W
```

Guardá los cambios resultantes en `composer.json` y `composer.lock` dentro del repositorio del proyecto.

## Alcance

Este paquete administra las dependencias compartidas de Composer. Los archivos fuente de OG Framework se mantienen en sus rutas actuales dentro de cada proyecto y se gestionan por separado de este metapaquete.

## Temas sugeridos para GitHub

`php` · `composer` · `metapackage` · `outergate` · `og-framework`
