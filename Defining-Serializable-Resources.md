Defining serializable Resources is as easy as just implementing the IMorphonSerializable interface in your custom Resource script!

## How to `Serialize()`?
In the `Serialize()` function, you have to fill up the data Dictionary with the data you want to be saved.

**Pro tip:** If you make the function virtual, you can override and use `base.Serialize()` in inherited classes, so you don't have to reserialize the base class!

**!Important!** The data you store in the Dictionary should be `Variants` that can be parsed by Godots Json class!
For example:
- string
- any number type
- bool
- array
- dictionary

## How to `Deserialize()`?
In the `Deserialize()` function, you have to load back data from the data Dictionary.
You can use Godots `.As<T>()` function to parse the `Variants` back to their original type.

```cs

using Godot;
using Morphon;

[GlobalClass]
public partial class AnimalResource : Resource, IMorphonSerializable
{
    [Export] public string Name;
    [Export] public int Age;

    public virtual void Serialize(out Dictionary<string, Variant> data)
    {
        data = new()
        {
            { "Name", Name },
            { "Age", Age }
        };
    }
    public virtual void Deserialize(Dictionary<string, Variant> data)
    {
        Name = data["Name"].As<string>();
        Age = data["Age"].As<int>();
    }
}
```

## But sometimes you will have `Resources` with other `Resources` in them. So what should you do?
Well it depends.

### If you have IMorphonSerializable Resources in your custom Resource
it's very easy to serialize them!
You can use the `MorphonAutoSerializer.Serialize(OtherResource)` function that will return a Dictionary, with the serialized data in it.
Then you can just add that to the data Dictionary!

Deserializing is very similar. You just use the `MorphonAutoSerializer.Deserialize(Variant)` function that returns an IMorphonSerializable object.
Then you can cast it back to the original type.

```cs
using Godot;
using Morphon;

[GlobalClass]
public partial class Dog : AnimalResource
{
    [Export] public Dog DogFriend;

    public override void Serialize(out Dictionary<string, Variant> data)
    {
        base.Serialize(out data);

        if (DogFriend != null)
        {
            data.Add("DogFriend", MorphonAutoSerializer.Serialize(DogFriend));
        }
    }
    public override void Deserialize(Dictionary<string, Variant> data)
    {
        base.Deserialize(data);

        //This check allow the variable to be null
        if (data.ContainsKey("DogFriend"))
        {
            DogFriend = (Dog)MorphonAutoSerializer.Deserialize(data["DogFriend"]);
        }
    }
}
```

### If you have a built-in Resource in your custom Resource
you will have to make sure it is not **local to scene**!
If it's not, you can just put it in the data `Dictionary` and it's path will be saved.
When you get the object back in the `Deserialize()` function, the object will already be loaded back!

If it is then sadly the system can't save it.

```cs

using System.Linq;
using Godot;
using Morphon;
using Godot.Collections;

[GlobalClass]
public partial class Dog : AnimalResource
{
    [Export] public Texture2D Icon;

    public override void Serialize(out Dictionary<string, Variant> data)
    {
        base.Serialize(out data);

        if (Icon != null)
        {
            data.Add("Icon", Icon);
        }
    }
    public override void Deserialize(Dictionary<string, Variant> data)
    {
        base.Deserialize(data);

        if (data.ContainsKey("Icon"))
        {
            Icon = data["Icon"].As<Texture2D>();
        }
    }
}
```