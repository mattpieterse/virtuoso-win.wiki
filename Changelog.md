# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [[2025w11a]] - 2025-11-20

### Added

#### Infrastructure
- GitHub Actions CI Orchestrator workflow with branch validation
- SonarQube static code analysis workflow with Windows-latest runner
- Custom GitHub Action for enforcing branch naming conventions (main, staging, rollback/*, topic/*, debug/*, tests/*)
- Comprehensive .gitignore covering Visual Studio, .NET, Node.js, Python, and system-specific files

#### Application Core
- WPF application bootstrapping with dependency injection using Microsoft.Extensions.DependencyInjection
- ReactiveUI integration for MVVM architecture with source generators
- FluentUI (WPF-UI) integration with custom theming support
- Application entry point with startup lifecycle management (App.xaml/App.xaml.cs)
- Assembly-level theme information configuration

#### UI Components
- Shell window with FluentWindow, navigation view, title bar, and dialog hosting
- Home view with MVVM structure (HomeView.xaml, HomeViewModel)
- Deck view with MVVM structure and navigation intent handling (DeckView.xaml, DeckViewModel)
- NavigationView with header and footer menu items
- Mica backdrop effect for modern Windows 11 appearance

#### Services
- IThemeService and ThemeService for dynamic theme switching (Light/Night themes)
- IToastService and ToastService for UI notifications with six variants (Success, Warning, Failure, Details, Default, Primary)
- Navigation service integration with WPF-UI
- Content dialog service integration
- Snackbar service for toast notifications (10-second timeout)

#### Theming
- Theme infrastructure with dynamic ResourceDictionary management
- Light theme configuration (Theme.Light.xaml)
- Night theme configuration (Theme.Night.xaml)
- Custom colors resource dictionary (Colors.xaml)
- ApplicationThemeManager integration for system theme synchronization

#### Localization
- Lepo.i18n YAML-based localization system
- English (US) translation resources (Translations-en-US.yaml)
- English (GB) translation resources (Translations-en-GB.yaml) set as default culture
- String localizer service with culture-specific resource loading

#### Navigation
- INavigationIntent interface for typed navigation patterns
- DeckNavigationIntent implementation with argument passing
- Message bus integration for navigation event propagation
- INavigableView interface for view discovery
- Navigation header with Home and Decks sections
- Navigation footer with theme toggle functionality

#### Development
- Project solution file (Virtuoso.sln)
- .NET 8.0 Windows WPF project configuration
- Nullable reference types enabled
- JetBrains Annotations for enhanced code analysis
- NuGet package configuration with CommunityToolkit.Mvvm, ReactiveUI.WPF, and WPF-UI

[0.1.0]: https://github.com/mattpieterse/virtuoso-win/releases/tag/v0.1.0