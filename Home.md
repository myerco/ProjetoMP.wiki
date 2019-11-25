# Projeto Plataforms 
* Unreal 4.23 - C++
* Visual Studio 2019

## Criando o projeto
### Diretório de trabalho :  
     D:\UnrealProjects\
### Unreal Project Browser | New Project | C++ | Third Person  
![Criando o projeto](https://user-images.githubusercontent.com/7862070/69011156-eeaa1380-093d-11ea-9aee-f933714e30ac.PNG)  
## Estrutura de diretórios.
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
## Estrutura de Objetos/Classes
    GamePlays
      PlataformsGameInstance (GameInstance e MenuInterface)
        // Eventos públicos
        void Host
        void Join
        void LoadMenu
        void HideMenu
      GameMode  GameModeBase
    Characters
      PlataformsPlayerCharacter (Character) 
    Plataforms 
      PlataformObject (StaticMeshActor)
      PlataformTrigger (Actor) 
    UI
      MainMenu (UserWidget)
        void SetMenuinterface
        class UButton* Host
        class UButton* Join
        void HostServer()
      MenuInterface (Interface)
        virtual void Host()=0

1. [GameModeBase](https://docs.unrealengine.com/en-US/API/Runtime/Engine/GameFramework/AGameModeBase/index.html)
1. [GameInstance](https://docs.unrealengine.com/en-US/API/Runtime/Engine/Engine/UGameInstance/index.html)
1. [Character](https://docs.unrealengine.com/en-US/API/Runtime/Engine/GameFramework/ACharacter/index.html)
1. [StaticMeshActor](https://docs.unrealengine.com/en-US/API/Runtime/Engine/Engine/AStaticMeshActor/index.html)
1. [Actor](https://docs.unrealengine.com/en-US/API/Runtime/Engine/GameFramework/AActor/index.html)
1. [UserWidget](https://docs.unrealengine.com/en-US/API/Runtime/UMG/Blueprint/UUserWidget/index.html)
1. [Interface](https://docs.unrealengine.com/en-US/API/Runtime/CoreUObject/UObject/UInterface/index.html)
    
## Criando mapas
### **File->New Level| Default**
     UI/LevelTest  
### **File->New Level| Empty Level**
     UI/MainMenu  
     UI/TravelMap
## Criando classes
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

