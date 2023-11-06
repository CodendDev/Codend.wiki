## 04.09.2023

* Data utworzenia encji Entity.CreatedOn. Aktualizowanie jej w SaveChanges w DbContext
* Dodanie interfejsu DbContextu. Warstwa aplikacji ma dostep do DbSetow
* IStringValueObject, konfiguracja StringValueObjectow w entity framework
* Konfiguracja UserId jako kolumna, usuniecie tabeli userow
* Project commandy crud

## 05.09.2023

* Dodawanie domyślnych ProjectTaskStatusów podczas tworzenia projektu
* Commandy do ProjectTask crud
* Interfejs kreatora ProjectTasków. IProjectTaskCreator wykorzystuje ProjectTaskProperties do tworzenia obiektów z klas dziedziczących z abstrakcyjnego ProjectTask. Używane do prostego tworzenia CreateProjectTaskCommandHandler dla klas dziedziczących z ProjectTask.

## 06.09.2023
* Refactor ProjectController, status codes
* Poprawienie commanda do tworzenia ProjectTask
* Query GetProjectTaskById
* Jak zrobic update task command

## 07.09.2023
* Docker compose do uruchomienia aplikacji lokalnie bez tworzenia konfiguracji

## 08.09.2023
* Docker compse z frontendem

## 09.09.2023
* UpdateProjectTaskCommand, IProjectTaskUpdater, UpdateProjectTaskProperties. Aktualizowanie tasków w taki sam sposób co tworzenie. Problem z updatowaniem nullowalnych właściwości. ShouldUpdate<T> do aktualizowania właściwości.

## 10.09.2023
* Interfejsy jako kontrakty do komunikacji miedzy kontrolerami a commandami
* Refaktoryzacja do AbstractProjectTask

## 11.09.2023
* Uproszczenie commandow i handlerow do updatowania taskow - wyrzucenie IProjectTaskUpdater, aktualizowanie taskow z hanlderow przy pomocy domain methods.
* Refactor create task method w domain, uproszczenie createProperties w tasku

## 13.09.2023
* User stories add i delete

## 14.09.2023
* Zwracanie typu taska w TaskResponse. Typ tasku to nazwa klasy.
* User story update
* ProjectTaskCommandHandler HandleUpdate agregowanie Result za pomocą extension method

## 15.09.2023
* Epic domain model
* Epic create update delete command
* Story update z epicId
* Wywalenie shitu z UpdateTaskRequestow jeden ShouldUpdate, abstrakcyjny EntityId. Jak zmapować CreateTask requesty do commandow?????
* Metody ShouldUpdateBinder do latwiejszego tworzenia commanda, zamiana nulla w dont update, konwersja wrapped types

## 16.09.2023
* Przeniesienie CreateTask requestow do kontraktow
* Metody konwertujace guida do EntityId<T>

## 18.09.2023
* Story validatory
* Dodawanie i usuwanie ProjectMembera
* Refactor ApiErrorow, generyczne StrinValueObject errory

## 25.09.2023
* Wyczyszczenie warningow :)
* TaskStatus curd

## 06.11.2023
* słabe zaplnaowanie klas sprawiło że mamy milion zapytań sql 💀💀💀 Silnie typowane entity id powodują problemy z konwersją typów w enttity framework 💀