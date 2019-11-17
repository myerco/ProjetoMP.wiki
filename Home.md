# Projeto Plataforms 
* Unreal 4.23 - C++
* Visual Studio 2019

## 1. Criando o projeto
* Diretório de trabalho :  
    D:\UnrealProjects\
* Unreal Project Browser | New Project | C++ | Third Person  
![Criando o projeto](https://user-images.githubusercontent.com/7862070/69011156-eeaa1380-093d-11ea-9aee-f933714e30ac.PNG)  
## 2. Estrutura de diretórios C++ Classes.  
**Source/Charecters** : Classes para os personagens (Players ou NPC).      
**Source/GamePlays**: Classes para os controles do jogo (Game Instance, Game Mode e etc).    
**Source/Plataforms**: Classes para o tipo plataforma (Triggers, Objetos e ambiente).  
**Source/UI**: Classes para os elementos de interface com usuários.  
## 3. Estrutura de diretórios.  
**Assets**  
**Blueprints**  
**Blueprints/Characters**  
**Blueprints/Plataforms**  
**Maps**  
**UI**  
**UI/Hud**  
**UI/Lobby**  
**UI/MainMenu**  
## 4. Criando mapas  
**File->New Level| Default**: UI/LevelTest  
**File->New Level| Empty Level**:UI/MainMenu  
**File->New Level| Empty Level**:UI/TravelMap  
## 5. Configurando projeto
### **Edit->Project Settings**
     Project Name: Plataforms  
     Editor Startup Map: LevelTest  
     Game Default Map: LevelTest  
     Transition Map: TravelMap  
     Server Default Map: LevelTest  
## Referências  
    https://docs.unrealengine.com/en-US/Engine/UMG/UserGuide/index.html  
    https://fonts.google.com/  
    http://benhumphreys.ca/unreal/ui-bindwidget/  

