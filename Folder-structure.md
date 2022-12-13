### Ordner

```shell
pantry-app
 ┣ 📂src
 ┃ ┣ 📂Pantry.Mobile
 ┃ ┃ ┣ 📂Cells
 ┃ ┃ ┃ ┃ ┣ 📜ArticleCard.xaml
 ┃ ┃ ┃ ┃ ┗ 📜ArticleCard.xaml.cs
 ┃ ┃ ┃ ┣ 📂Interactors
 ┃ ┃ ┃ ┃ ┗ 📜ShellNavigationWrapper.cs
 ┃ ┃ ┃ ┣ 📂Platforms
 ┃ ┃ ┃ ┃ ┣ 📂Android
 ┃ ┃ ┃ ┃ ┗ 📂iOS
 ┃ ┃ ┃ ┣ 📂Resources
 ┃ ┃ ┃ ┣ 📂Views
 ┃ ┃ ┃ ┃ ┣ 📜MainPage.xaml
 ┃ ┃ ┃ ┃ ┗ 📜MainPage.xaml.cs
 ┃ ┣ 📂Pantry.Mobile.Core
 ┃ ┃ ┣ 📂Infrastructure
 ┃ ┃ ┃ ┣ 📂Abstractions
 ┃ ┃ ┃ ┣ 📂Auth0
 ┃ ┃ ┃ ┃ ┗ 📜Auth0Client.cs
 ┃ ┃ ┃ ┣ 📂Extensions
 ┃ ┃ ┃ ┃ ┗ 📜AccountExtensions.cs
 ┃ ┃ ┃ ┣ 📂Helpers
 ┃ ┃ ┃ ┃ ┗ 📜ObservableRangeCollection.cs
 ┃ ┃ ┃ ┣ 📂Services
 ┃ ┃ ┃ ┃ ┗ 📜SettingsService.cs
 ┃ ┃ ┣ 📂Models
 ┃ ┃ ┃ ┗ 📜AccountModel.cs
 ┃ ┃ ┣ 📂ViewModels
 ┃ ┃ ┃ ┗ 📜SettingsViewModel.cs
 ┣ 📂tests
 ┃ ┣ 📂Pantry.Mobile.Tests.Core
 ┃ ┃ ┗ 📜Pantry.Mobile.Tests.Core.csproj
 ┣ 📜Pantry.sln
```

### Erklärung

Alle Ordner innerhalb der `pantry-app` Solution sind jeweils eigene C#-Projekte mit eigenen Abhängigkeiten (Projekt Referenzen).

- **ROOT**<br />
Beinhaltet die Solution, Readme und Code-Richtlinien.
- **src**<br />
Unter diesem Ordner sind alle Projekte für die Applikation zu finden.
- **tests**<br />
Hier sind alle Test und deren Hilfsprojekte zu finden.

#### Src

- **Pantry.Mobile**<br />
Enthält das .Net MAUI Projekt mit den Plattformen iOS und Android sowie die Views.
- **Pantry.Mobile.Core**<br />
Im Core sind die Services, Models und ViewModels abgelegt.

#### Tests

- **Pantry.Mobile.Tests.Core**<br />
Hier werden die Unittests abgelegt.
