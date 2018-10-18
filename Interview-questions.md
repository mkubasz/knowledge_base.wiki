**Solid**  
_Single-Responsibility Principle_  
Jedna klasa odpowiada za jeden konkretny mechanizm w naszej aplikacji.  
_Open/Closed Principle_  
Komponent aplikacji powinien być otwarty na dodawanie nowych funkcjonalności, ale zamknięty na zmienianie obecnych.  
_Liskov Substitution Principle_  
Najlepiej oddaje przykład wzorzec strategia. Czyli kilka klas ze wspólną częścią ma typ bazowy, który może zastępować podtyp.  
_Interface Segregation Principle_  
Interfejs posiada niezbędne metody, które są w pełni użyteczne przy implementacji ich w klasie.  
_Dependency Inversion Principle_  
Typ bazowy nie powinien rozwiązywać konkretnego problemu. Typ bazowy nie powinien być zależny od typów niskopoziomowych.  
**Dry**  
Don’t repeat yourself - autmotatyzuj każdą czynnośc, które się powtarzają, w kodzie staraj się tworzyć moduły, które unikną powtarzalności kodu.  
**KISS**  
keep it simple,stupid - rób jak najprościej, żeby działało. Bez komplikacji.  
**Kolekcje** 
1. Lista - uporządkowana kolekcja, zwana sekwencją. Im większa kolekcja tym wolniejsza jest O(n), jest dobra do operacjach na kolekcji jak dodawanie, usuwanie i pobieranie pierwszego lub ostatniego elementu.
2. Set - kolekcja bez powtarzających się elementów. Operowanie na set jest szybsze O(1), jednak zajmuje więcej pamięci.

**Wzorce projektowe**  
Singleton - często nazywany anty-patternem. Oznacza stworzenie klasy, która może mieć tylko jedną instancję.  
Builder-  
Dekorator - 
Obserwator
Event Emitter  
**Wzorce architektoniczne**  
MVC - Model View Controller - nie stosować przy mobilnych :P najgorzej się testuje.  
MVP - Model View Presenter - Presenter to jeden widok.  
MVVM - Model View ViewModel + Coordinator - najlepsze połączenie.
Jeden ViewModel to moduł w widoku. Coordinator odopowiada za cały widok. ViewModel to najczęściej stream na obiekt.  
MVI - Model View Intent - podobny do mvvm  
DI - dependency injection - Dagger2, Koin  
Reactive Programming - RxJava, RxAndroid  
sposoby przechowywania danych - shared preferences  
Retrofit - zapytania http  
SQLite - wbudowana baza danych w androida  
Room - persistence layer - odpowiada za obudowanie zapisywania danych i ich manipulowaniem  
Picasso/Glide - image services and caching  
DSL - Domain Specific Language - sposób zarządzania obiektami przez bloki...  
Coroutines - Programowanie ansychroniczne
Activity może istnieć bez layouta.  
Activity lifecycle - LifecycleObserver or.  
* onCreate() onStart() onResume()
* onPause() onStop() -> OnResume() -> OnStart() onDestroy()   

Bundle - mapowanie z kluczy do wartości Parcelable.  
Bundle z Fragment - bundle.put() I figment.setArguments(bundle). Można odczytać do bundle przez getArguments(). 
AsyncTask - uproszczona forma paralizmu.  
* Metody, które implementuje onPreExecture, doInBackground(), onProgressUpdate(), onPostExecture().
  
Service - dla krótkich tasków, bez UI. Jeśli potrzeba długich tasków trzeba użyć threads.  
IntentService - dla tasków długotrwałych bez komunikacji z MainThread. Osobny thread. Jeśli trzeba się skomunikować to przy użyciu broadcast lub Main Thread handlera.  
Service foreground and background.  
**Wzorce architektoniczne**  

Anko jest fajne i nie jest xmlem :D  
SQL - joiny, relacje….  
Recyclerview - animacje  
Run, let -> it  
Let, also -> this  
Apply, with -> this argument  
When -> pattern matching  