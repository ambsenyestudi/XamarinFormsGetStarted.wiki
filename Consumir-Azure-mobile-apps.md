# Introducción
Si somos relativamente nuevos en la programación de aplicaciones o simplemente apreciamos no tener que trabajar demasiado, Microsoft ha hecho un paquete nuget perfecto para nosotros si tenemos una Azure Mobile App que consumir.

## Gestionando el paquete nuget
Solo tenemos que instalar el paquete nuget para todos nuestros proyectos,(el proyecto pcl y los projectyos nativos)
Para ello busamos Microsoft.Azure.Mobile.Client en nuestro gestor de paquetes nuget y lo instalamos

## Inicialicar los proyectos nativos
En el caso de android

    `protectedoverridevoidOnCreate(Bundle bundle)
    {
        base.OnCreate(bundle);
        Microsoft.WindowsAzure.MobileServices.CurrentPlatform.Init();
    }`

En el caso de IOS