# Introducción
Si somos relativamente nuevos en la programación de aplicaciones o simplemente apreciamos no tener que trabajar demasiado, Microsoft ha hecho un paquete nuget perfecto para nosotros si tenemos una Azure Mobile App que consumir.

# Gestionando el paquete nuget
Solo tenemos que instalar el paquete nuget para todos nuestros proyectos,(el proyecto pcl y los projectyos nativos)
Para ello busamos Microsoft.Azure.Mobile.Client en nuestro gestor de paquetes nuget y lo instalamos

# Inicialicar los proyectos nativos
Para poder usar el packete nuget que nos emos descargado de forma correcta tenemos que inicializarlo durante la incialización de las apliaciones nativas. Veamos como se hacer

## Inicicalizar Azure Mobile Client en el proyecto Android
En el caso de android vamos al archivo MainActivity.cs

    protected override void OnCreate(Bundle bundle)
    {
        ...
        base.OnCreate(bundle);
        Microsoft.WindowsAzure.MobileServices.CurrentPlatform.Init();
        ...
    }

## Inicicalizar Azure Mobile Client en el proyecto IOS
En el caso de IOS vamos al App Delegate

    public override bool FinishedLaunching(UIApplication app,NSDictionary options)
    {
     
        Microsoft.WindowsAzure.MobileServices.CurrentPlatform.Init();
        ...
    }


