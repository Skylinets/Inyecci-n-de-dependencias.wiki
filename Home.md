
# Onboarding: Inyección de Dependencias en Kotlin con Ejemplos
La inyección de dependencias es un patrón de diseño de software que se utiliza en la programación orientada a objetos y en la programación funcional para reducir el acoplamiento entre las distintas partes de un programa.

En esencia, la inyección de dependencias consiste en pasar los objetos o componentes necesarios a un objeto en lugar de que este los cree por sí mismo. De esta manera, un objeto no necesita conocer los detalles de cómo se crean los objetos que necesita para funcionar, lo que lo hace más flexible y fácil de mantener.
# ¿Qué es la Inyección de Dependencias?
La inyección de dependencias es una técnica de programación que permite separar la creación de objetos de su uso. Esto significa que no es necesario que un objeto cree a otro para poder utilizarlo, sino que se delega esta tarea a un tercero, conocido como contenedor de dependencias.
En lugar de instanciar directamente objetos, se definen las dependencias necesarias para una clase y se delega su creación a un contenedor de dependencias. El contenedor se encarga de crear las instancias de los objetos necesarios y de inyectarlos en la clase que los necesita.
## Ejemplos de Inyección de Dependencias en Kotlin
A continuación, se presentan algunos ejemplos de cómo implementar la inyección de dependencias en Kotlin utilizando las librerías Koin y Dagger.
## Dagger
Dagger es un framework de inyección de dependencias para aplicaciones Kotlin y Java. La inyección de dependencias es una técnica que se utiliza para mejorar la modularidad y la escalabilidad de las aplicaciones mediante la eliminación de acoplamiento entre componentes.

Dagger utiliza anotaciones y metaprogramación para generar código que realiza la inyección de dependencias de manera automática. Al utilizar Dagger, se definen los objetos y sus dependencias en un grafo de objetos y Dagger se encarga de crear e inyectar las dependencias de manera automática en tiempo de ejecución.

En Kotlin, Dagger se puede utilizar con la misma facilidad que en Java, y existen anotaciones específicas de Kotlin para la definición de componentes y módulos. Dagger es ampliamente utilizado en aplicaciones Android y en otros proyectos de Java y Kotlin debido a su facilidad de uso y la mejora de la modularidad y la escalabilidad que proporciona.
Para utilizar Dagger en un proyecto de Kotlin, primero es necesario agregar la dependencia correspondiente en el archivo Gradle:
<pre><code class="language-kotlin">
dependencies {
    implementation 'com.google.dagger:dagger:2.35.1'
    kapt 'com.google.dagger:dagger-compiler:2.35.1'
}
</code></pre>
A continuación, se define el módulo de dependencias en un archivo separado:
<pre><code class="language-kotlin">
@Module
class MyModule {
    @Provides
    fun provideMyService(): MyService = MyServiceImpl()

    @Provides
    fun provideMyViewModel(myService: MyService): MyViewModel = MyViewModelImpl(myService)
}
</code></pre>
En este ejemplo, se define un módulo con dos dependencias: un servicio (MyService) y un ViewModel (MyViewModel). La dependencia del ViewModel se resuelve mediante la anotación @Provides y el parámetro myService.
Finalmente, se inicializa Dagger en la aplicación:
<pre><code class="language-kotlin">
class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()
        DaggerMyComponent.create().inject(this)
    }
}
</code></pre>
## Dagger 2
Dagger 2 y [`Hilt`](https://github.com/Skylinets/Inyecci-n-de-dependencias/wiki/Hilt) son dos frameworks de inyección de dependencias para aplicaciones de Android que se utilizan para gestionar la creación y administración de objetos y componentes dentro de una aplicación.

Aquí te dejo un ejemplo de cómo utilizar [`Hilt`](https://github.com/Skylinets/Inyecci-n-de-dependencias/wiki/Hilt) con Dagger 2 en una aplicación de Android:
1. Agregar las dependencias necesarias en el archivo build.gradle del proyecto:
<pre><code class="language-kotlin">
dependencies {
    // Dagger 2
    implementation 'com.google.dagger:dagger:2.x'
    annotationProcessor 'com.google.dagger:dagger-compiler:2.x'

    // Hilt
    implementation 'com.google.dagger:hilt-android:2.x'
    annotationProcessor 'com.google.dagger:hilt-android-compiler:2.x'
}
</code></pre>
2. Configurar la aplicación para que utilice Hilt en la clase Application:
<pre><code class="language-kotlin">
@HiltAndroidApp
class MyApp : Application() {
    // ...
}
</code></pre>

3. Crear un módulo que proporcione las dependencias necesarias:
<pre><code class="language-kotlin">
@Module
@InstallIn(ActivityComponent::class)
object MyModule {
    @Provides
    fun provideMyDependency(): MyDependency {
        return MyDependencyImpl()
    }
}
</code></pre>
4. Utilizar la dependencia en una actividad:




<pre><code class="language-kotlin">
@AndroidEntryPoint
class MyActivity : AppCompatActivity() {

    @Inject lateinit var myDependency: MyDependency

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_my)

        // Utilizar la dependencia
        myDependency.doSomething()
    }
}
</code></pre>

En este ejemplo, se utiliza [`Hilt`](https://github.com/Skylinets/Inyecci-n-de-dependencias/wiki/Hilt) para inyectar una dependencia llamada "MyDependency" en una actividad de Android. Hilt utiliza Dagger 2 para gestionar la creación y administración de objetos y componentes dentro de la aplicación. El módulo "MyModule" proporciona la implementación concreta de "MyDependency" y se instala en el componente ActivityComponent. La anotación @AndroidEntryPoint en la actividad indica que Hilt debe inyectar las dependencias necesarias en ella. 


## Koin
Koin es una librería de inyección de dependencias para Kotlin que utiliza una sintaxis sencilla y no requiere de anotaciones.
Con Koin, los desarrolladores pueden definir los objetos y componentes que necesitan sus aplicaciones en un archivo de configuración separado, lo que hace que la aplicación sea más modular y fácil de mantener. Además, Koin utiliza una sintaxis declarativa en lugar de una sintaxis imperativa, lo que hace que sea más fácil de entender y de utilizar.
<br> 
En resumen, Koin es un framework de inyección de dependencias simple y fácil de usar para aplicaciones de Kotlin que ayuda a mejorar la modularidad, la mantenibilidad y la calidad del software.
<br> 

Para utilizar Koin en un proyecto de Kotlin, primero es necesario agregar la dependencia correspondiente en el archivo Gradle:
<pre><code class="language-kotlin">
dependencies {
    implementation 'org.koin:koin-core:3.0.2'
}
</code></pre>
A continuación, se define el módulo de dependencias en un archivo separado:
<pre><code class="language-kotlin">
val myModule = module {
    single { MyService() }
    factory { MyViewModel(get()) }
}
</code></pre>
En este ejemplo, se define un módulo con dos dependencias: un servicio (MyService) y un ViewModel (MyViewModel). La dependencia del ViewModel se resuelve automáticamente mediante la función get().
Finalmente, se inicializa Koin en la aplicación:
<pre><code class="language-kotlin">
class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()
        startKoin {
            modules(myModule)
        }
    }
}
</code></pre>
Con esto, se pueden utilizar las dependencias definidas en el módulo en cualquier parte de la aplicación.
## Conclusión
La inyección de dependencias es una técnica de programación muy útil para la gestión de dependencias de objetos en una aplicación. En Kotlin, se pueden utilizar diferentes librerías para implementar esta técnica de manera sencilla y eficiente, como Koin y Dagger. Con estas herramientas, se pueden definir fácilmente módulos de dependencias y utilizarlos en cualquier parte de la aplicación.
