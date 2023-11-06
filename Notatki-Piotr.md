## Przed 28.08.2023 - rozpoczęcie pracy

* Założenie repozytorium
* Research na temat clean architecture
* Podstawowy diagram klas
* Implementacja pierwszych abstrakcji (entity, aggregate, generic repo)

## 28.08.2023

* Rozpoczęcie pisania zadanek na asanie
* Szablon do CQRS
* Pierwsze migracje
* Value objects template -> debata na temat value objectów i bussiness rules

## 29.08.2023

* Tworzenie properties do ProjectTask
* Dodanie enuma dla priority oraz rozmyślanie nad statusem
* Dodanie nowego enitiy dla statusu
* Value objecty dla ProjectTask oraz ProjectTaskStatus + ich domain errory
* Pierwszy kłopot z ef związany z strongly typed Id oraz wieloma definicjami relacji w konfiguracji

## 30.08.2023

* ProjectTask domain methods pisane
* Rozmyślanie nad agregatem

## 31.08.2023

* Pisanie Project domain methods
* Podjęcie decyzji na temat rozdzielnej domeny z persistence
* Version i sprint domain methods

## 01.09.2023

* Dokończenie Pisania Project domain methods
* Dodanie domain methods dla statusu.

## 04.09.2023

* Stworzenie string value objectów i czyszczenie metod domeny

## 05.09.2023

* Stawianie docker-compose z fusionauth i konfiguracja w projekcie

## 06.09.2023

* Zaimplementowanie autentykacji z fusionauth - komendy, kontroler, serwis oraz context accessor.

## 11.09.2023

* Research na temat autokonfiguracji fusionauth
* Implementacja kickstart dla fusionauth
* Poprawa implementacji IdentityProvidera (ContextAccessor)

## 12.09.2023

* Rozpoczęcie prac nad walidacją - dodanie custom exception handlera
* Stworzenie klasy api error nadpisującej IError z FluentResults
* Napisanie ValidationPipeline, który automatycznie wywołuje walidatory dla command i query
* Implementacja pierwszego walidatora, dla ProjectCreateCommand.
* Ujednolicenie ApiErrorResponse.

## 13.09.2023

* Stworzenie entity projectMember, jej konfiguracji, repozytorium i migracji
* Dodanie nowego projectMember z ownerem w trakcie tworzenia projektu
* Utworzenie walidatorów dla UpdateProject i DeleteProject
* Nowe NotFoundValidationException i poprawa ValidationBehavior

## 14.09.2023

* Stworzenie walidatorów dla CreateProjectTask, DeleteProjectTask, UpdateProjectTask.
* Przerzucenie odpowiedzialności sprawdzania istnienia obiektów do handlerów.

## 15.09.2023

* Przerobienie endpointów, żeby posiadały tagi [FromRoute] [FromBody], poprawa requestów itd.

## 18.09.2023

* Refactor błędów autentykacji, przerobienie validation pipeline dodanie validatorów do login i register

## 19.09.2023

* Dalsze przerabianie endpointów, tym razem dodanie {projectId:guid} do route w zależynch od projektu entity.
* Przerobienie requestów, żeby nie posiadały projectId.
* Rozpoczęcie praz nad autoryzacją - przeglądanie rozwiązań - implementacja z użyciem authorization handlera, jednak po przemyśleniu to nie najlepsze rozwiązanie.

## 25.09.2023

* Utworzenie pierwszego query (get projects) z paginacją, sortowaniem i text searchem.

## 26.09.2023

* Dalsze dodawanie zadanek związanych z querry i obmyślanie potrzebnych elementów na backendzie

## 27.09.2023

* Utworzenie GetProjectTaskStatues query.
* Utworzenie GetMembers query.

## 28.09.2023

* Poprawiania PR do zadanka z 27.09.2023.

## 29.09.2023

* Dodawanie statusu do epic i story. 
* Utworzenie domyślnego statusu w projekcie.

## 02.10.2023

* Poprawanie błędów związanych ze statusem.
* Ujednolicenie requestów, komend i query aby zawierały Typowane id zamiast guidów.

## 03.10.2023

* Poprawa błędów ujednolicania typów.
* Dodanie getByIdQuery dla epic i story.

## 04.10.2023

* Poprawa response typów w login i register.
* Dodanie storyId to base/bugifxTaskResponseType oraz id do boardProjectTaskResponse.

## 05.10.2023

* Napisanie testów dla commandHandlerów Epiców.

## 08.10.2023

* Utworzenie resolvera, upraszczającego zwracanie result'ów w kontrolerach
* Przepisanie metod w kontrolerach używając resolvera

## 24-25.10.2023

* Research i implementacja lexorank.

## 26.10.2023

* Rozwiązywanie problemów i dalsza implementacja uproszczonego systemu Lexorank.
* Query dla GetProjectBacklog

## 27.10.2023

* Dodanie możliwości zmiany IsFavourite. (Endpoint + Command)

## 06.11.2023

* Dodanie taskType do BoardTaskResponse