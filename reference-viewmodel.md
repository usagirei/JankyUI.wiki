# ViewModels

ViewModels are object instances that keep track of the state of your Interface.

In JankyUI, a ViewModel must be a **public** class, and any property you want to bind to, and its value must also be **public**.

Sample Code:
```csharp
// Supported Class
public class ViewModel {
   // ---- Fields ----
   // Supported
   public static string StaticField; 

   // Supported
   public string InstanceField;

   // Not Supported
   private string InstanceField;

   // ---- Properties ----
   // Supported, but if used with say, Textboxes, its value can't be updated
   public static string StaticProperty { get; }

   // Supported
   public string StaticProperty { get; set; } 

   // Not Supported
   private string PrivatePropertyOfPublicType { get; set; }

   // Not Supported - PrivateViewModel itself is not public
   public object PublicPropertyOfPrivateType { get; set; } = new PrivateViewModel();

   // ---- Methods ----
   // Supported
   public void Callback(JankyEventArgs args) { }

   // Supported
   public static void Callback(JankyEventArgs args) { }

   // Not Supported
   private void PrivateCallback(JankyEventArgs args) { }
}

// Not Supported Class
private class PrivateViewModel {
   /*
   * Anything inside this class is also not supported
   */
}
```
