На конференции Mobius 2018, проходившей в Санкт-Петербурге, ребята из Revolut: Roman Yatsina и Ivan Vazhnov представили доклад о [мультиплатформенной архитектуре на Kotlin для iOS и Android](https://mobiusconf.com/en/2018/spb/talks/5scrjaz2ieoyw2ikwwawek/). 

После доклада захотелось попробовать возможности Kotlin/Native для написания мультиплатформенного кода, который мог бы использоваться одновременно на iOS и Android. Решено было немного переписать [демо проект из доклада](https://bitbucket.org/ivan_vazhnov/mobius_multiplatform/) для того чтобы он загружал список публичных репозиториев юзера из Github со списком веток / бранчей к каждому репозиторию.

## Структура проекта

```
multiplatform
├─ android
├─ common
├─ ios
├─ platform-android
└─ platform-ios
```

## Общий модуль

`common` - общий модуль, в котором находится только Kotlin код без каких-либо платформоспецифичных зависимостей. В нем так же могут находиться интерфейсы или декларации классов/функций без имплементации, которая зависит от конкретной платформы. Такие декларации позволяют использовать платформозависимый код в `common` модуле. 

В нашем проекте в этом модуле находится бизнес логика приложения: модели данных, презентеры, интеракторы, интерфейсы для доступа к Github без имплементации.

Приведем для примера некоторые из классов.

**Интерфейс для доступа к Github:**

```kotlin
expect class ReposRepository {
    suspend fun getRepositories(): List<GithubRepo>
    suspend fun getBranches(repo: GithubRepo): List<GithubBranch>
}
```

Обратите внимание на ключевое слово `expect`. Это часть механизма *expected* и *actual* деклараций. Общий  модуль может объявить *expected* декларацию, для которой в платформенных модулях должна быть *actual* реализация. По ключевому слову `suspend` можно так же понять что в проекте используются [корутины (coroutines)](https://kotlinlang.org/docs/reference/coroutines.html), подробнее об этом чуть позже.

**Интерактор** 

```kotlin
class ReposInteractor(
        private val repository: ReposRepository,
        private val context: CoroutineContext
) {

    suspend fun getRepos(): List<GithubRepo> {
        return async(context) { repository.getRepositories() }
                .await()
                .map { repo ->
                    repo to async(context) {
                        repository.getBranches(repo)
                    }
                }
                .map { (repo, task) ->
                    repo.branches = task.await()
                    repo
                }
    }
}
```

Интерактор содержит себе логику взаимодействия асинхронных операций: сначала загружается список репозиториев с помощью `getRepositories()`, а затем для каждого репозитория загружается список бранчей `getBranches(repo)`. Механизм `async/await` используется для построения цепочки асинхронных вызовов. 

**Интерфейс `ReposView`**  для UI.

```kotlin
interface ReposView: BaseView {
    fun showRepoList(repoList: List<GithubRepo>)
    fun showLoading(loading: Boolean)
    fun showError(errorMessage: String)
}
```

**Презентер**.  Логика использования UI задана одинаково для обоих платформ.

```kotlin
class ReposPresenter(
        private val uiContext: CoroutineContext,
        private val interactor: ReposInteractor
) : BasePresenter<ReposView>() {

    override fun onViewAttached() {
        super.onViewAttached()
        refresh()
    }

    fun refresh() {
        launch(uiContext) {
            view?.showLoading(true)
            try {
                val repoList = interactor.getRepos()
                view?.showRepoList(repoList)
            } catch (e: Throwable) {
                view?.showError(e.message ?: "Can't load repositories")
            }
            view?.showLoading(false)
        }
    }
}
```

**Что еще могло бы войти в общий модуль?**

Среди прочего в общий модуль можно было бы поместить логику парсинга JSON. Во многих проектах эта логика достаточно сложна, и реализация её в общем модуле гарантировала бы одинаковое трактование данных приходящих с сервера для iOS и Android.

К сожалению в библиотеке сериализации [kotlinx.serialization](https://github.com/Kotlin/kotlinx.serialization) на данный момент [поддержка Kotlin/Native еще не реализована](https://github.com/Kotlin/kotlinx.serialization/issues/86). 

Другим варинтом могло бы быть написание своей или портирование на Kotlin одной из наиболее простых существующих Java библиотек (без использования рефлексии или каких-либо сторонних зависимостей). Однако подобная работа выходит за рамки тестового проекта.

## Платформенные модули

Платформенные модули `platform-android` и `platform-ios` содержат в себе как платформозависимую реализацию интерфейсов и классов которые были объявлены в `common` модуле, так и любой другой платформоспецифичный код. Эти модули также пишутся с использованием Kotlin.

Посмотрим на реализацию класса `ReposRepository` объявленного в `common` модуле.

**platform-android**

```kotlin
actual class ReposRepository(
        private val baseUrl: String,
        private val userName: String
) {
    private val api: GithubApi by lazy {
        Retrofit.Builder()
                .addConverterFactory(GsonConverterFactory.create())
                .addCallAdapterFactory(CoroutineCallAdapterFactory())
                .baseUrl(baseUrl)
                .build()
                .create(GithubApi::class.java)
    }

    actual suspend fun getRepositories() =
            api.getRepositories(userName)
                    .await()
                    .map { apiRepo -> apiRepo.toGithubRepo() }

    actual suspend fun getBranches(repo: GithubRepo) =
            api.getBranches(userName, repo.name)
                    .await()
                    .map { apiBranch -> apiBranch.toGithubBranch() }
}
```

В реализации под андроид используется библиотека `Retrofit` с адаптером конвертирующем вызовы в совместимый с корутинами формат. Обратите внимание на ключевое слово `actual`, о котором говорилось ранее.

**platform-ios**

```kotlin
actual open class ReposRepository {

    actual suspend fun getRepositories(): List<GithubRepo> {
        return suspendCoroutineOrReturn { continuation ->
            getRepositories(continuation)
            COROUTINE_SUSPENDED
        }
    }

    actual suspend fun getBranches(repo: GithubRepo): List<GithubBranch> {
        return suspendCoroutineOrReturn { continuation ->
            getBranches(repo, continuation)
            COROUTINE_SUSPENDED
        }
    }

    open fun getRepositories(callback: Continuation<List<GithubRepo>>) {
        throw NotImplementedError("iOS project should implement this")
    }

    open fun getBranches(repo: GithubRepo, callback: Continuation<List<GithubBranch>>) {
        throw NotImplementedError("iOS project should implement this")
    }
}
```

Можно заметить что `actual` реализация класса `ReposRepository` для iOS в платформенном модуле не содержит конкретную реализацию взаимодействия с сервером.  Вместо этого вызывается метод `suspendCoroutineOrReturn` из стандартной библиотеки Kotlin, который позволяет прервать выполнение и получить колбэк `continuation`, который нужно вызвать по завершению работы в бэкграунде. Этот колбэк передается в функцию, которая будет переопределена в XCode проекте, где и будет реализано взаимодействия с сервером (на Swift или Objective-C). Значение `COROUTINE_SUSPENDED` здесь сигнализирует о том, что выполнение приостановлено (suspended) и результат не будет возвращен немедленно.

## iOS приложение

Это XCode проект, который использует `platform-ios` модуль как обычный Objective-C фреймворк. 

Для того чтобы собрать `platform-ios` во фреймворк используется gradle плагин *konan*. Его настройки в файле: `platform-ios/build.gradle`:

```
apply plugin: 'konan'

konanArtifacts {
    framework('KMulti', targets: ['iphone_sim']) {
    ...
```

KMulti - это префикс для фреймворка, все Kotlin классы из `common` и `platform-ios` модулей в XCode проекте будут иметь этот префикс.

После комманды

`./gradlew :platform-ios:compileKonanKMultiIphone_sim`

фреймворк можно найти в директории `/kotlin_multiplatform/platform-ios/build/konan/bin/ios_x64`. Его нужно добавить в XCode проект. 

Вот так выглядит конкретная реализация класса `ReposRepository`. Взаимодействие с сервером реализовано с помощью библиотеки **Alamofire**.

```swift
class ReposRepository: KMultiReposRepository {
  ...
  override func getRepositories(callback: KMultiStdlibContinuation) {
    let url = baseUrl.appendingPathComponent("users/\(githubUser)/repos")
    Alamofire.request(url)
      .responseJSON { response in
        if let result = self.reposParser.parse(response: response) {
          callback.resume(value: result)
        } else {
          callback.resumeWithException(exception: KMultiStdlibThrowable(message: "Can't parse github repositories"))
        }
    }
  }
  
  override func getBranches(repo: KMultiGithubRepo, callback: KMultiStdlibContinuation) {
    let url = baseUrl.appendingPathComponent("repos/\(githubUser)/\(repo.name)/branches")
    Alamofire.request(url)
      .responseJSON { response in
        if let result = self.branchesParser.parse(response: response) {
          callback.resume(value: result)
        } else {
          callback.resumeWithException(exception: KMultiStdlibThrowable(message: "Can't parse github branches"))
        }
    }
  }
}
```

## Android приложение

С андроид проектом все достаточно просто - это обычное приложение с зависимостью на `platform-android` модуль.

```
dependencies {
	implementation project(':platform-android')
```

по сути он состоит из одной `ReposActivity` которая реализует интерфейс `ReposView`

```kotlin
override fun showRepoList(repoList: List<GithubRepo>) {
    adapter.items = repoList
    adapter.notifyDataSetChanged()
}

override fun showLoading(loading: Boolean) {
    loadingProgress.visibility = if (loading) VISIBLE else GONE
}

override fun showError(errorMessage: String) {
    Toast.makeText(this, errorMessage, Toast.LENGTH_LONG).show()
}
```

## Корутины, iOS и магия

Говоря о корутинах и магии. Вообще-то на текущий момент [корутины не поддерживаются в Kotlin/Native](https://github.com/Kotlin/kotlinx.coroutines/issues/246). Работа в этом направлении идет, но она еще не закончена.

Каким же образом у нас в общем модуле используются корутины и функции `async/await`? Тем более в платформенном модуле для iOS.

Дело в том, что в `common` модуле определены `expect` функции async, launch и класс Deferred. Эти сигнатуры скопированы из [kotlinx.coroutines](https://github.com/Kotlin/kotlinx.coroutines)

```kotlin
import kotlin.coroutines.experimental.Continuation
import kotlin.coroutines.experimental.CoroutineContext

expect fun <T> async(context: CoroutineContext, block: suspend () -> T): Deferred<T>

expect fun <T> launch(context: CoroutineContext, block: suspend () -> T)

expect suspend fun <T> withContext(context: CoroutineContext, block: suspend () -> T): T

expect class Deferred<out T> {
    suspend fun await(): T
}
```

**Android**

Для Android все довольно просто - в платформенном модуле `platform-android` эти декларации мапятся в свои реализации из kotlinx.coroutines:

```
actual fun <T> async(context: CoroutineContext, block: suspend () -> T): Deferred<T> {
    return Deferred(async {
        kotlinx.coroutines.experimental.withContext(context, block = block)
    })
}
```

**iOS**

С iOS все намного сложнее. Как было сказано выше мы передаем колбэк `continuation` (KMultiStdlibContinuation) в функции которые должны работать асинхронно. По завершению работы у колбэка будет вызван соответствующий метод `resume` или `resumeWithException`:

```swift
  override func getBranches(repo: KMultiGithubRepo, callback: KMultiStdlibContinuation) {
    let url = baseUrl.appendingPathComponent("repos/\(githubUser)/\(repo.name)/branches")
    Alamofire.request(url)
      .responseJSON { response in
        if let result = self.branchesParser.parse(response: response) {
          callback.resume(value: result)
        } else {
          callback.resumeWithException(exception: KMultiStdlibThrowable(message: "Can't parse github branches"))
        }
    }
  }
```

Для того чтобы результат вернулся назад из `suspend` функции нужно реализовать интерфейс `ContinuationInterceptor`. Этот интерфейс отвечает за то как будет обрабатываться колбэк: в каком потоке вернется результат, и вернется ли он вообще - для этого используется функция `interceptContinuation`. 

```kotlin
abstract class ContinuationDispatcher :
        AbstractCoroutineContextElement(ContinuationInterceptor), ContinuationInterceptor {

    override fun <T> interceptContinuation(continuation: Continuation<T>): Continuation<T> {
        return DispatchedContinuation(this, continuation)
    }

    abstract fun <T> dispatchResume(value: T, continuation: Continuation<T>): Boolean
    abstract fun dispatchResumeWithException(exception: Throwable, continuation: Continuation<*>): Boolean
}

internal class DispatchedContinuation<T>(
        private val dispatcher: ContinuationDispatcher,
        private val continuation: Continuation<T>
) : Continuation<T> {

    override val context: CoroutineContext = continuation.context

    override fun resume(value: T) {
        if (dispatcher.dispatchResume(value, continuation).not()) {
            continuation.resume(value)
        }
    }

    override fun resumeWithException(exception: Throwable) {
        if (dispatcher.dispatchResumeWithException(exception, continuation).not()) {
            continuation.resumeWithException(exception)
        }
    }
}
```

В `ContinuationDispatcher` имеется абстрактные методы, реализация которых будет зависеть от того в каком потоке должно происходить выполнение.

Реализация для UI потока:

```kotlin
import platform.darwin.*

class MainQueueDispatcher : ContinuationDispatcher() {

    override fun <T> dispatchResume(value: T, continuation: Continuation<T>): Boolean {
        dispatch_async(dispatch_get_main_queue()) {
            continuation.resume(value)
        }
        return true
    }

    override fun dispatchResumeWithException(exception: Throwable, continuation: Continuation<*>): Boolean {
        dispatch_async(dispatch_get_main_queue()) {
            continuation.resumeWithException(exception)
        }
        return true
    }
}
```

Реализация для бэкграунд потока:

```kotlin
import konan.worker.*

class DataObject<T>(val value: T, val continuation: Continuation<T>)
class ErrorObject<T>(val exception: Throwable, val continuation: Continuation<T>)

class AsyncDispatcher : ContinuationDispatcher() {

    val worker = startWorker()

    override fun <T> dispatchResume(value: T, continuation: Continuation<T>): Boolean {
        worker.schedule(TransferMode.UNCHECKED, {DataObject(value, continuation)}) {
            it.continuation.resume(it.value)
        }
        return true
    }

    override fun dispatchResumeWithException(exception: Throwable, continuation: Continuation<*>): Boolean {
        worker.schedule(TransferMode.UNCHECKED, {ErrorObjeвыct(exception, continuation)}) {
            it.continuation.resumeWithException(it.exception)
        }
        return false
    }
}
```

Теперь мы можем использовать асинхронный диспетчер в интеракторе:

```swift
let interactor = KMultiReposInteractor(
   repository: repository,
   context: KMultiAsyncDispatcher()
)
```

и диспетчер главного потока в презентере:

```swift
let presenter = KMultiReposPresenter(
   uiContext: KMultiMainQueueDispatcher(),
   interactor: interactor
)
``` 

## Выводы

Плюсы

* Реализовали достаточно сложную (асинхронную) бизнес логику и логику отображения данных в общем модуле. 
* Мы разрабатываем нативное приложения используя нативные библиотеки и инструменты (Android Studio, XCode). Нам доступны все возможности любой из платформ напрямую.
* Оно работает!

Минусы

* Все Kotlin/Native решения в проекте имеют эксперементальный статус. Использовать подобные решения в продакшн коде явно не стоит.
* Нет поддержки корутин для Kotlin/Native из коробки. Надеюсь эта проблема решится в ближайшее время. Это позволило бы значительно ускорить и упростить написание мультиплатформенных проектов.
* iOS проект будет работать только на `arm64` устройствах (модели начиная с iPhone 5s).


## Ссылки

* [Видеозапись доклада о мультиплатформенной архитектуре на Kotlin для iOS и Android](https://youtu.be/HmDYBra3hAo?t=12428)
* [Проект на Github](https://github.com/shakurocom/kotlin_multiplatform)