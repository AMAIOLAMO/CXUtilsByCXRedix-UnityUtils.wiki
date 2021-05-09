#### Attributes:
 + The Attributes in CXUtils are useful for testing in unity editor
 + [**BackgroundColorAttribute**](#BackgroundColorAttribute)
 + [**ForeColorAttribute**](#ForeColorAttribute)
 + [**LabelAttribute**](#LabelAttribute)
 + [**NotNullAttribute**](#NotNullAttribute)
 + [**AsLayerAttribute**](#AsLayerAttribute)
 + [**AsTagAttribute**](#AsTagAttribute)
 + [**DisableWhenAttribute**](#DisableWhenAttribute)
 + [**HideInInspectorWhenAttribute**](#HideInInspectorWhenAttribute)
 + [**PasswordAttribute**](#PasswordAttribute)
 + [**ReadonlyAttribute**](#ReadonlyAttribute)
 + [**LimitMinAttribute**](#LimitMinAttribute)
 + [**LimitMaxAttribute**](#LimitMaxAttribute)
 + [**LimitMinIntAttribute**](#LimitMinIntAttribute)
 + [**LimitMaxIntAttribute**](#LimitMaxIntAttribute)
 
 + ### BackgroundColorAttribute
 + set's the background color of a field inside unity's inspector window.
 
 ```csharp
 [BackgroundColor(string hexColor, bool onlyThisField = false)]
 ```

 ```csharp
 // sets the background color into white (#FFFFFF) and also tells it to set to this field only
 [BackgroundColor("#FFFFFF", true)]
 [SerializeField] private float dummyValue;
 ```

 + ### ForeColorAttribute
 + set's the foreground color of a field inside unity's inspector window.
 
 ```csharp
 [ForeColor(string hexColor, bool onlyThisField = false)]
 ```

 ```csharp
 // sets the foreground color into green (#00FF00) and also tells it to set to this field only
 [ForeColor("#00FF00", true)]
 [SerializeField] private float dummyValue;
 ```

 + ### LabelAttribute
 + override / sets the target field's label to another label.
 
 ```csharp
 [Label(string label)]
 ```

 ```csharp
 // sets the label of this field to "Hello World" 
 [Label("Hello World")]
 [SerializeField] private float dummyValue;
 ```

 + ### NotNullAttribute
 + tells the unity inspector that this field must not be null.
 
 ```csharp
 [NotNull]
 ```

 ```csharp
 // this will force unity's inspector to tell you that
 // this should be not null inorder to play / build / run
 [NotNull]
 [SerializeField] private RigidBody playerRigidBody;
 ```

 + ### AsLayerAttribute
 + This makes unity recognize an integer value as a layer value
 
 ```csharp
 [AsLayer]
 ```

 ```csharp
 // this will make unity recognize this as a layer
 [AsLayer]
 [SerializeField] private int layerID;
 ```

 + ### AsTagAttribute
 + This makes unity recognize an string value as a tag value
 
 ```csharp
 [AsTag]
 ```

 ```csharp
 // this will make unity recognize this as a layer
 [AsTag]
 [SerializeField] private string playerTag;
 ```
 
 + ### DisableWhenAttribute
 + This disables a field using the field value as condition
 
 ```csharp
 [DisableWhen(string fieldName)]
 ```

 ```csharp
 [DisableWhen("disableAbove")]
 [SerializeField] private string something;

 [SerializeField] private bool disableAbove;
 ```

 + ### HideInInspectorWhenAttribute
 + This hides the field in inspector using the field value as condition
 
 ```csharp
 [HideInInspectorWhen(string fieldName)]
 ```

 ```csharp
 [DisableWhen("advanceSettings")]
 [SerializeField] private bool something;

 [SerializeField] private bool advanceSettings;
 ```

 + ### PasswordAttribute
 + This changes the current string field into a password field (doesn't affect content stored)
 
 ```csharp
 [Password]
 ```

 ```csharp
 [Password]
 [SerializeField] private string loginPassword;
 ```

 + ### ReadonlyAttribute
 + This makes the field readonly
 
 ```csharp
 [Readonly]
 ```

 ```csharp
 [Readonly]
 [SerializeField] private bool youCantPressThis;
 ```

 + ### LimitMinAttribute
 + Limits the target value above a certain threshold
 
 ```csharp
 [LimitMin(float minValue)]
 ```

 ```csharp
 [LimitMin(0f)]
 [SerializeField] private float youCantGoDownBelowZero;
 ```

 + ### LimitMinIntAttribute
 + Limits the target value above a certain threshold
 
 ```csharp
 [LimitMinInt(int minValue)]
 ```

 ```csharp
 [LimitMinInt(0)]
 [SerializeField] private int youCantGoDownBelowZero;
 ```

  + ### LimitMaxAttribute
 + Limits the target value below a certain threshold
 
 ```csharp
 [LimitMax(float maxValue)]
 ```

 ```csharp
 [LimitMax(10f)]
 [SerializeField] private float youCantGoAboveTen;
 ```

 + ### LimitMaxIntAttribute
 + Limits the target value below a certain threshold
 
 ```csharp
 [LimitMaxInt(int maxValue)]
 ```

 ```csharp
 [LimitMaxInt(10)]
 [SerializeField] private int youCantGoAboveTen;
 ```

---

***Made by CXRedix Licensed Under MIT***