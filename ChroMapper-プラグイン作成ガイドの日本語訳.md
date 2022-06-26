オリジナル
- https://github.com/Caeden117/ChroMapper/blob/master/PLUGINS.md

# Plugin Guide

ChroMapper has it's own included basic Plugin loader, and can load plugins from the `Plugins` folder at the root of it's directory.

These Plugins can be used to add more functionality to the editor, or perhaps customize and edit the look and feel of the program, or to simply develop code that would not make sense to be contained to a separate fork of ChroMapper.

## Plugin Project Setup
* In Visual Studio, create a new Class Library that targets .NET Framework. .NET Standard and .NET Core are untested, use at your own risk.
* Add a reference to the core ChroMapper file, `Main.dll`. It can be found in the `ChroMapper_Data/Managed` folder.
* Add references to any other ChroMapper or Unity library you may need. These can also be found in the `ChroMapper_Data/Managed` folder:
    * `UnityEngine.CoreModule.dll` - The core of Unity. Reference this if you need access to the Unity engine.
    * `UnityEngine.UI.dll` - Unity's UI system. Reference this if you want to create custom UI.
    * `Unity.TextMeshPro.dll` - The text system used by ChroMapper.
    * `Unity.InputSystem.dll` - The new Input System, heavily used by ChroMapper.
    * `UnityEngine.InputLegacyModule.dll` - The legacy Input System, which is a bit simpler to use.
    * `FileBrowser.dll` - The cross-platform File Browser system used by ChroMapper.
    * `Intersections.dll` - ChroMapper's custom made, fast raycasting system.
    * `Plugins.dll` - Contains ChroMapper's JSON library, if you don't want to import your own.
* Create a class that ChroMapper will load that looks like the example below.
* Build your project, and put the built `.dll` file into your `Plugins` folder.

```csharp
[Plugin("Plugin Name")]
public class Plugin
{
    [Init]
    private void Init()
    {
        Debug.Log("Plugin has loaded!");
    }
		
    [Exit]
    private void Exit()
    {
        Debug.Log("Application has closed!");
    }
}
```

For now the plugin interface is very barebones, it may be expanded upon in the future.

## ExtensionButtons
You can register your own buttons to appear on the in editor right side pop out panel. You should do this in your plugin's, `Init` function or some time before the editor scene starts.

To register a button simply call
```csharp
ExtensionButton button = ExtensionButtons.AddButton(iconSprite, "This is the tooltip", OnButtonClick);
```
AddButton returns an `ExtensionButton` which you can use if you wish to change the buttons properties after you've registered it.

## Requirement Checks(要件チェック)
ChroMapper `0.7.386`で、マップの要件と提案のための新しいモジュールシステムが追加されました。この新しいシステムにより、外部プラグインは、マップが特定のMODや機能を提案したり、要求したりするための独自のチェックを登録することができるようになりました。

現在、ChroMapperには、以下のMODのための6つの要件チェックが組み込まれています:
- Chroma 2.0
- Chroma 1.0
- Noodle Extensions
- Mapping Extensions
- Cinema
- Sound Extensions

### Custom Requirement Checks(カスタム要件チェック)
独自の要件チェックを作成するには、ChroMapperの抽象クラスであるRequirementCheckを継承したC#のクラスファイルを新規に作成し、必要なものを実装してください。

```csharp
public class MyCustomModCheck : RequirementCheck
{
    public override string Name => "Mod or Feature Name";

    public override RequirementType IsRequiredOrSuggested(BeatSaberSong.DifficultyBeatmap mapInfo, BeatSaberMap map)
    {
        return RequirementType.None;
    }
}
```
ChroMapper に要件チェックを登録するには、静的メソッド `RequirementCheck.RegisterRequirement` を呼び出し、そのインスタンスをカスタム要件チェックに渡します。

```csharp
[Plugin("My Plugin")]
public class MyPlugin
{
    [Init]
    private void Init()
    {
        RequirementCheck.RegisterRequirement(new MyCustomModCheck());
    }
}
```

#### `Name`
この `Name` プロパティは、`_requirements` または `_suggestions` 配列の内部に格納されるものです。ChroMapper で検出する必要のある Mod の名前と一致することを確認してください。

#### `IsRequiredOrSuggested`(必須または推奨)
このメソッドは、マップと難易度情報を処理し、要件や提案を追加すべきかどうかを判断する。これは3つの値を持つ列挙型である`RequirementType`を返します:
- `RequirementType.Requirement`: これが返された場合、ChroMapperはNameプロパティをその難易度の要件として追加します。
- `RequirementType.Suggestion`: これが返された場合、ChroMapperは、難易度の提案として、Nameプロパティを追加します。
- `RequirementType.None`: これが返された場合、ChroMapperは何も行いません。これは、ほとんどの場合、デフォルト値として設定する必要があります。

## Legal

Some users might be thinking: What about GPLv2? Wouldn't these plugins be forced to be distributed and released under GPLv2?

After carefully reviewing the GPLv2 license, I have decided that these plugins would fall under this clause:

```
If identifiable sections of that work are not derived from the Program, and can be reasonably considered independent and separate works in themselves, then this License, and its terms, do not apply to those sections when you distribute them as separate works.
```

Essentially: No, GPLv2's infamous "viral" effect will not apply to plugins you create for ChroMapper.

In a little more detail: I will not consider plugins for ChroMapper to be derived from it, and will instead consider them as independent and separate works, thereby making GPLv2 not apply Sections 2 and 3, which talks about making source code and modifications available under the same license.