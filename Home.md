# Projeto Plataforms 
* Unreal 4.23 - C++
* Visual Studio 2019

## 1. Criando o projeto
### Diretório de trabalho :  
     D:\UnrealProjects\
### Unreal Project Browser | New Project | C++ | Third Person  
![Criando o projeto](https://user-images.githubusercontent.com/7862070/69011156-eeaa1380-093d-11ea-9aee-f933714e30ac.PNG)  
## 2. Estrutura de diretórios.
### Source (C++)
     Charecters: Classes para os personagens (Players ou NPC).      
     GamePlays: Classes para os controles do jogo (Game Instance, Game Mode e etc).    
     Plataforms: Classes para o tipo plataforma (Triggers, Objetos e ambiente).  
     UI: Classes para os elementos de interface com usuários.  
### Content
     Assets
       images  
     Blueprints  
       Characters  
       Plataforms  
     Maps  
     UI  
       Hud  
       Lobby  
       MainMenu  
## 4. Criando mapas
### **File->New Level| Default**
     UI/LevelTest  
### **File->New Level| Empty Level**
     UI/MainMenu  
     UI/TravelMap
## 5. Criando classes
### File->New C++ Class | Show All Classes
     Parent Class:GameInstance 
     Name:MPGameInstance
     Path:"D:\UnrealProjects\ProjetoMP\Source\ProjetoMP\GamePlays\MPGameInstance.cpp"     

     Parent Class:StaticMeshActor
     Name:SMPlataform
     Path:"D:\UnrealProjects\ProjetoMP\Source\ProjetoMP\Plataforms\SMPlataform.cpp"     

     Parent Class:Actor
     Name:PlataformTrigger
     Path:"D:\UnrealProjects\ProjetoMP\Source\ProjetoMP\Plataforms\PlataformTrigger.cpp"     

     Parent Class:UserWidget
     Name:MainMenu
     Path:"D:\UnrealProjects\ProjetoMP\Source\ProjetoMP\UI\MainMenu.cpp"

     Parent Class:Interface
     Name:MenuInterface
     Path="D:\UnrealProjects\ProjetoMP\Source\ProjetoMP\UI\MenuInterface.cpp"  
### Organiza as outras classes nos diretórios corretos.

## 6. Configurando projeto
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

