```
public Action ok_action, cancel_action, close_action = null;
```

Invoke System.Action actions to prompt panel (excluding 'PromptType.StrictPanel' type) when:
* Clicked "OK" button - ok_action
* Clicked close (X) button - close_action
  * Can also be invoked by clicking off the panel when supported
* Clicked "Cancel" button - cancel_action
```
public string okName = "OK", cancelName = "Cancel";
```
Change button text
```
public string promptText = "";
```
Custom text for panel's header
```
/// <summary>
/// A specific structure for instantiating and configuring prepared objects.
/// </summary>
public List<IEventInterface> additionalObjects = new List<IEventInterface>();
```
Legacy option to include preloaded objects (Button, Input Field, Dropdown) into prompt panel.

Use PromptExtensions.PlaceGameobjectInside instead (after preparing initialized prompt object with `Prompts.PreparePrompt(Prompt prompt, bool keepAlive = false)`)
```
public PromptType promptType = PromptType.Normal;
```

Specify prompt type (one of the following: Normal, YesOnly, ExitOnly, StrictPanel).
* Normal: has "OK" and "Cancel" buttons, has close (X) button, can be closed by clicking off panel.
* YesOnly: only has "OK" button, has close (X) button, can be closed by clicking off panel.
* ExitOnly: only has close (X) button, can be closed by clicking off panel.
* StrictPanel: has no buttons, cannot be closed by clicking off panel. Automatically closes after 1 second if closingTime variable is not set. 

```
public float openingTime = 0, closingTime = 0;
```
Sets the delay for opening/closing the panel. StrictPanel by default uses closingTime = 1f.
```
public bool closeOnBgClick = true;
```
Allows closing panel by clicking off the prompt's panel. Invokes close_action on click.
```
    /// <summary>
    /// Keeps prompt panel alive for later usage. 
    /// </summary>
    public bool keepAlive = false;
```
Prompt's panel would be disabled for later use if set to true (when calling ClosePanel() or by clicking any buttons inside panel).

Otherwise destroys Prompt object and all associated objects inside it.
```
    /// <summary>
    /// Contains generated panel. Don't know why I did call it like that :/
    /// </summary>
    public GameObject associatedPrefab;
    public PromptPanel promptPanel;
```
Contains reference to prompt's panel GameObject.
```
    public void ResetActions()
    {
        ok_action = null;
        cancel_action = null;
        close_action = null;
    }
```
Method to reset all buttons actions.
```
    public Prompt()
    {

    }
    public Prompt(string text)
    {
        promptText = text;
    }
    public Prompt(PromptType type)
    {
        promptType = type;
    }
```
Basic constuctors to initialize Prompt class.