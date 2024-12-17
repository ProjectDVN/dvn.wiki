To control most of the engine there are a set of events that can be called.

Simply define a class like below:

```d
public final class Events : DvnEvents
{
	import zid;
	import dvn.views.gameview;

	public:
	final:
	// override events here ...
}
```

Then override the event functions you need.

Ex.

```d
public final class Events : DvnEvents
{
	import zid;
	import dvn.views.gameview;

	public:
	final:
	override void renderGameViewCharacterName(SceneCharacterName characterName, Label label, Panel panel)
	{
		panel.position = IntVector(150, 150); // The name panel will always be displayed at 150,150
	}
}
```

Afterwards call the function `DvnEvents.setEvents(new Events);` to set the events.

This can be called in your main function (In most cases it will be called mainEx)

Full event function list:

```d
// Global
// Called when the game is loading
void loadingGame() {}
// Called when the game has loaded
void loadedGame() {}
// Called when a game is being saved (Requires import dvn.gamesettings)
void savingGame(SaveFile[string] saves, SaveFile saveFile) {}

// Act View
// Called when the act view begins to be displayed
void beginActView(string actName, string continueText, string background, string sceneName) {}

// Called when the act view background is rendered
void renderActBackgroundImage(Image image) {}
// Called when the act view title is rendered
void renderActTitleLabel(Label label) {}
// Called when the act view begin label is rendered
void renderActBeginLabel(Label label) {}

// Called when the act view has been displayed
void endActView() {}

// Game View
// Called when the scripts are loading
void loadingGameScripts() {}
// Called when the scripts has been loaded
void loadedGameScripts(SceneEntry[string] scenes) {}

// Called when a scene is being rendered
void beginGameView(string sceneName, string loadBackground, string loadMusic) {}

// Called when a scene is being handled
void beginHandleScene(SceneEntry scene, SceneEntry nextScene, bool isEnding) {}

// Called when music is being played
void playingMusic(string music) {}
// Called when sound effects are being played
void playingSound(string sound) {}

// Called when the overlay is being rendered
void renderGameViewOverplayBegin(Panel overlay) {}
// Called when the background has been rendered
void renderGameViewBackground(Image background) {}
// Called when a character has been rendered
void renderGameViewCharacter(SceneCharacter character, Image image) {}
// Called when an image has been rendered
void renderGameViewImage(SceneImage image, Image imageComponent) {}
// Called when an animation has been rendered
void renderGameViewAnimation(SceneAnimation animation, Animation animationComponent) {}
// Called when the dialogue panel has been rendered
void renderGameViewDialoguePanel(Panel panel) {}
// Called when the character name has been rendered
void renderGameViewCharacterName(SceneCharacterName characterName, Label label, Panel panel) {}
// Called when an option label has been rendered
void renderGameViewOption(Label option) {}
// Called when the save button has been rendered
void renderGameViewSaveButton(Button button) {}
// Called when the exit button has been rendered
void renderGameViewExitButton(Button button) {}
// Called when the settings button has been rendered
void renderGameViewSettingsButton(Button button) {}
// Called when the overlay has been rendered
void renderGameViewOverplayEnd(Panel overlay) {}

// Called when a scene has finished rendering
void endGameView() {}

// Settings View
// Called when a dropdown is rendered in the settings view
void renderSettingsDropDown(DropDown dropdown) {}
```

# Production Example

Here's an example used in production by a visual novel that uses Project DVN.

```d
private const buttonBackgroundColor = "f48fb1";
private const buttonBackgroundBottomColor = "f06292";
private const buttonBorderColor = "ec407a";
private const buttonShadowColor = "000";

private const dropDownBackgroundColor = "f48fb1";
private const dropDownBorderColor = "ec407a";
private const dropDownShadowColor = "000";

public final class Events : DvnEvents
{
	import zid;
	import dvn.views.gameview;

	public:
	final:
	// Adds a logo to the act view
	override void renderActTitleLabel(Label label)
	{
		auto window = label.window;
		auto view = label.view;

		auto logoImage = new Image(window, "LogoAlt");
		view.addComponent(logoImage);
		logoImage.position = IntVector(window.width - logoImage.width, 0);
		logoImage.show();
	}

	// Changes the color of the save button
	override void renderGameViewSaveButton(Button button)
	{
		button.defaultPaint.backgroundColor = buttonBackgroundColor.getColorByHex;
		button.defaultPaint.backgroundBottomColor = buttonBackgroundBottomColor.getColorByHex;
		button.defaultPaint.borderColor = buttonBorderColor.getColorByHex;
		button.defaultPaint.shadowColor = buttonShadowColor.getColorByHex;

		button.hoverPaint.backgroundColor = button.defaultPaint.backgroundColor.changeAlpha(220);
		button.hoverPaint.backgroundBottomColor = button.defaultPaint.backgroundBottomColor.changeAlpha(220);
		button.hoverPaint.borderColor = button.defaultPaint.borderColor.changeAlpha(220);
		button.hoverPaint.shadowColor = buttonShadowColor.getColorByHex;

		button.clickPaint.backgroundColor = button.defaultPaint.backgroundColor.changeAlpha(240);
		button.clickPaint.backgroundBottomColor = button.defaultPaint.backgroundBottomColor.changeAlpha(240);
		button.clickPaint.borderColor = button.defaultPaint.borderColor.changeAlpha(240);
		button.clickPaint.shadowColor = buttonShadowColor.getColorByHex;

		button.restyle();
		button.show();
	}

	// Changes the color of the exit button
	override void renderGameViewExitButton(Button button)
	{
		button.defaultPaint.backgroundColor = buttonBackgroundColor.getColorByHex;
		button.defaultPaint.backgroundBottomColor = buttonBackgroundBottomColor.getColorByHex;
		button.defaultPaint.borderColor = buttonBorderColor.getColorByHex;
		button.defaultPaint.shadowColor = buttonShadowColor.getColorByHex;

		button.hoverPaint.backgroundColor = button.defaultPaint.backgroundColor.changeAlpha(220);
		button.hoverPaint.backgroundBottomColor = button.defaultPaint.backgroundBottomColor.changeAlpha(220);
		button.hoverPaint.borderColor = button.defaultPaint.borderColor.changeAlpha(220);
		button.hoverPaint.shadowColor = buttonShadowColor.getColorByHex;

		button.clickPaint.backgroundColor = button.defaultPaint.backgroundColor.changeAlpha(240);
		button.clickPaint.backgroundBottomColor = button.defaultPaint.backgroundBottomColor.changeAlpha(240);
		button.clickPaint.borderColor = button.defaultPaint.borderColor.changeAlpha(240);
		button.clickPaint.shadowColor = buttonShadowColor.getColorByHex;

		button.restyle();
		button.show();
	}

	// Changes the color of the settings button
	override void renderGameViewSettingsButton(Button button)
	{
		button.defaultPaint.backgroundColor = buttonBackgroundColor.getColorByHex;
		button.defaultPaint.backgroundBottomColor = buttonBackgroundBottomColor.getColorByHex;
		button.defaultPaint.borderColor = buttonBorderColor.getColorByHex;
		button.defaultPaint.shadowColor = buttonShadowColor.getColorByHex;

		button.hoverPaint.backgroundColor = button.defaultPaint.backgroundColor.changeAlpha(220);
		button.hoverPaint.backgroundBottomColor = button.defaultPaint.backgroundBottomColor.changeAlpha(220);
		button.hoverPaint.borderColor = button.defaultPaint.borderColor.changeAlpha(220);
		button.hoverPaint.shadowColor = buttonShadowColor.getColorByHex;

		button.clickPaint.backgroundColor = button.defaultPaint.backgroundColor.changeAlpha(240);
		button.clickPaint.backgroundBottomColor = button.defaultPaint.backgroundBottomColor.changeAlpha(240);
		button.clickPaint.borderColor = button.defaultPaint.borderColor.changeAlpha(240);
		button.clickPaint.shadowColor = buttonShadowColor.getColorByHex;

		button.restyle();
		button.show();
	}

	// Changes the color of the settings dropdowns
	override void renderSettingsDropDown(DropDown dropdown)
	{
		dropdown.defaultPaint.backgroundColor = dropDownBackgroundColor.getColorByHex;
		dropdown.defaultPaint.backgroundBottomColor = dropDownBackgroundColor.getColorByHex;
		dropdown.defaultPaint.borderColor = dropDownBorderColor.getColorByHex;
		dropdown.defaultPaint.shadowColor = dropDownShadowColor.getColorByHex;

		dropdown.hoverPaint.backgroundColor = dropdown.defaultPaint.backgroundColor.changeAlpha(220);
		dropdown.hoverPaint.backgroundBottomColor = dropdown.defaultPaint.backgroundBottomColor.changeAlpha(220);
		dropdown.hoverPaint.borderColor = dropdown.defaultPaint.borderColor.changeAlpha(220);
		dropdown.hoverPaint.shadowColor = dropDownShadowColor.getColorByHex;

		dropdown.restyle();
		dropdown.show();
	}
}
```