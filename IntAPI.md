### Weight and liquid unit fields
The module begins with some basic stuff that doesn't need spare chit-chat, so it will just be pasted in here with an additional comment or two
```cs
public const float ton = 25f; //Based on the 1000kg weight item's mass

/// <remarks>
/// For reference, a rod weighs around 3 kilograms
/// </remarks>
public const float kilogram = 0.025f;

public const float liter = 2.8f;
public const float syringe = 0.5f * liter;
public const float flask = liter;
public const float bloodTank = 5f * liter;

public static float LiquidUnitsToLiters(float num)
{
    return num / liter;
}

public static float LitersToLiquidUnits(float num)
{
    return num * liter;
}
```
### 'Math Plus'
The following few dozen lines of code are an informal module 'Math Plus'. It won't be its own module because that would upset the perfect balance of the modules, but I still like to group this together

### ChangeAlpha(this Color/Color32)
A method that returns a new Color or Color 32 struct with the alpha (opacity) value adjusted as you needed. Contains 2 overloads
```cs
public static Color ChangeAlpha(this Color color, float alpha)
{
    float trueAlpha = Mathf.Clamp01(alpha);
    return new Color(color.r, color.g, color.b, trueAlpha);
}

public static Color32 ChangeAlpha(this Color32 color, byte alpha)
{
    return new Color32(color.r, color.g, color.b, alpha);
}
```

### WaveClamp
While separated into 3 different methods, they are basically the same thing with minor tweaks.

#### WaveClamp01()
A special Clamp method with a very niche use case.

Say that you want to make a light that smoothly changes its brightness: You want the time between the light being at its brightest and at its dimmest to be 2 seconds. There is probably a better way to do this, but when I stumbled upon the issue, I created this method:
```cs
public static float WaveClamp01(float num, float period)
{
    return -0.5f * Mathf.Cos(num * Mathf.PI / period) + 0.5f;
}

//...

float timer;

public void Update()
{
    timer += Time.deltaTime;
    IntAPI.WaveClamp01(timer, 2f);
}
```
Ignoring the mathemagic, what this does is the following: When timer is 0, the method returns 0. Once it reaches 2, it will equal 1. Once it reaches 4, it will equal 0 again, and so on. The pattern goes as follows:

When timer is equal to *(even integer)* times period, it will equal 0. When it is equal to *(uneven integer)* times period, it will equal 1. The values between those 2 extremes change smoothly, because it's a wavey function you might remember and possibly even hate from school!

The other 2 functions work similarly, so the other 2 entries will be less texty

#### WaveClamp0x()
Almost the same thing as WaveClamp01(), but you can choose what it returns when timer equals *(uneven number)* times period.
```cs
public static float WaveClamp0x(float num, float period, float maxNum)
{
    if (maxNum == 0)
        ErrorNotify("WaveClamp0x(): maxNum cannot equal 0");
    float trueMaxNum = Mathf.Abs(maxNum);
    return trueMaxNum * (-0.5f * Mathf.Cos(num * Mathf.PI / period) + 0.5f);
}
```
Important notes: 
- maxNum cannot equal 0, because then the method becomes pointless.
- Currently, when you input a value less than 0, it will be made positive. This will be changed in the next update.

#### WaveClamp()
Almost the same thing as WaveClamp0x(), but you can choose what it returns when timer equals *(even number)* times period as well.
```cs
public static float WaveClamp(float num, float period, float minNum, float maxNum)
{
    if (maxNum == minNum)
        ErrorNotify("WaveClamp(): maxNum and minNum cannot be equal");
    return (maxNum - minNum) * (-0.5f * Mathf.Cos(num * Mathf.PI / period) + 0.5f) + minNum;
}
```
Important notes:
- maxNum cannot equal minNum, since then the method becomes pointless again
- if minNum is bigger than maxNum, then the function will begin with the highest rather than the lowest value.
- Do not ask how much cocaine was snorted in order to figure out that formula

### ToFloat(this byte) / ToByte(this float)
Two sister functions. The former returns **input / 255** as a float, the latter returns **input * 255** or 0 or 1 depending if you exited the bounds. These functions normalize a byte to a float and scale a float to a byte respectively.
```cs
public static float ToFloat(this byte value)
{
    float newValue = value;
    float returnValue = newValue / 255f;
    return Mathf.Clamp01(returnValue);
}

public static byte ToByte(this float value)
{
    float newValue = Mathf.Clamp01(value) * 255f;
    return (byte)newValue;
}
```

### Inv(this float)
Returns the reciprocal of the input float. Fancy way of saying that it takes a float and returns 1f / float. It will return 0f in case you input 0f.
```cs
public static float Inv(this float num)
{
    if (num == 0f) 
        return 0f;
    if (num == 1f)
        return 1f;
    return 1f / num;
}
```

### GetAbs(this Vector2/Vector3)
Returns the absolute value of the vector. In other words, it drops the minus from the values if there is a minus. Contains 2 overloads.
```cs
public static Vector2 GetAbs(this Vector2 originalVector)
{
    return new Vector2(Mathf.Abs(originalVector.x), Mathf.Abs(originalVector.y));
}

public static Vector3 GetAbs(this Vector3 originalVector)
{
    return new Vector3(Mathf.Abs(originalVector.x), Mathf.Abs(originalVector.y), Mathf.Abs(originalVector.z));
}
```

### Sum()
Sums together selected floats or ints. Contains 2 overloads.
```cs
public static float Sum(params float[] values)
{
    float sum = 0f;
    foreach (float value in values)
    {
        sum += value;
    }
    return sum;
}

public static int Sum(params int[] values)
{
    int sum = 0;
    foreach (int value in values)
    {
        sum += value;
    }
    return sum;
}
```

### Round()
The last method of Math Plus. Rounds a float to the selected number of decimal places. In other words, if you got 1.618 and you input 2 into decimalPlaces, the method will return 1.62
```cs
public static float Round(float value, int decimalPlaces)
{
    return Mathf.Round(value * Mathf.Pow(10, decimalPlaces)) / Mathf.Pow(10, decimalPlaces);
}
```

### ErrorNotify()
A special method that doesn't work on purpose. On top of not working, it will output an error message. If the user doesn't have Debug Logs on, a ModAPI.Notify() prompt will be generated. The next update will add an option whether it should do this or not, which will be false by default.
```cs
public static void ErrorNotify(object message)
{
    if (!UserPreferenceManager.Current.LogDebugMessages)
        ModAPI.Notify(message);
    throw new Exception($"{message}");
}
```

### IsFirstSpawn()
A method that checks if a GameObject has a special class. If it doesn't, this will return true and this special component will be added. If not, it will return false. This allows you to have lines of code that only run when an item is originally spawned in.
```cs
public static bool IsFirstSpawn(GameObject gameObject)
{
    if (gameObject.HasComponent<OnFirstSpawn>())
        return false;
    gameObject.AddComponent<OnFirstSpawn>();
    return true;
}
```

### IgnoreEntityCollision(this Collider2D)
This allows you to toggle collisions between a collider and a collider array. Useful for ensuring that some item cannot collide with an entity. There is an optional parameter that if set to true will also toggle the collisions between the colliders in the array.
```cs
public static void IgnoreEntityCollision(this Collider2D main, Collider2D[] others, bool ignColl, bool affectItself = false)
{
    foreach (Collider2D a in others)
    {
        IgnoreCollisionStackController.IgnoreCollisionSubstituteMethod(main, a, ignColl);
        foreach (Collider2D b in others)
        {
            if (a && b && a != b && a.transform != b.transform && affectItself)
                IgnoreCollisionStackController.IgnoreCollisionSubstituteMethod(a, b, ignColl);
        }
    }
}
```

### IgnoreCollision(this Collider2D)
A shorter way of writing **IgnoreCollisionStackController.IgnoreCollisionSubstituteMethod()**
```cs
public static void IgnoreCollision(this Collider2D main, Collider2D other, bool ignColl)
{
    IgnoreCollisionStackController.IgnoreCollisionSubstituteMethod(main, other, ignColl);
}
```

### Talk()
This method does something spectacular: It executes 2 methods, but in one line of code! (In this case, generates a prompt and plays a sound)
```cs
public static void Talk(this PhysicalBehaviour phys, object message, AudioClip clip)
{
    phys.PlayClipOnce(clip);
    ModAPI.Notify(message);
}
```

### AddAudioSource(this GameObject)
Allows you to add an AudioSource that behaves properly with slowing/stopping time. There is also an additional overload that allows you to copy an existing AudioSource into this new one. You can add multiple AudioSources to one GameObject. Both return the new AudioSource component.
```cs
public static AudioSource AddAudioSource(this GameObject gameObject)
{
    AudioSource audioSource = gameObject.AddComponent<AudioSource>();
    Global.main.AddAudioSource(audioSource, false);
    return audioSource;
}

public static AudioSource AddAudioSource(this GameObject gameObject, AudioSource originalAudioSource)
{
    AudioSource audioSource = gameObject.AddAudioSource();
    audioSource.clip = originalAudioSource.clip;
    audioSource.volume = originalAudioSource.volume;
    audioSource.pitch = originalAudioSource.pitch;
    audioSource.loop = originalAudioSource.loop;

    return audioSource;
}
```

### GetAllComponents<T>(this GameObject)
**GetComponents()**, **GetComponentsInChildren()** and **GetComponentsInParent()** summarized into one giant method.
```cs
public static T[] GetAllComponents<T>(this GameObject gameObject, bool includesInactive = false, bool getallParent = true, bool getAllChildren = true)
{
    List<T> allComponents = new List<T>();
    if (getallParent)
        allComponents.AddRange(gameObject.GetComponentsInParent<T>(includesInactive));
    if (getAllChildren)
        allComponents.AddRange(gameObject.GetComponentsInChildren<T>(includesInactive));
    allComponents.AddRange(gameObject.GetComponents<T>());

    return allComponents.ToArray();
}
```

### Move<T>(this List<T>)
Takes an item from a List and moves it onto another position.
```cs
public static void Move<T>(this List<T> list, T item, int newIndex)
{
    if (newIndex < 0)
        ErrorNotify("Move(): newIndex cannot be below 0!");
    if (!list.Contains(item))
        ErrorNotify("Move(): The list does not contain the item!");
    list.Remove(item);
    list.Insert(newIndex, item);
}
```
Important notes:
- newIndex cannot be below zero, obviously
- Make sure that the element is actually found within the List

### CreatePhysicalObject()
A new overload of ModAPI's method, but this one also has an afterSpawn variable. It only plays once though. You should probably use SpawnableAssetPlus too (hint hint, wink wink).
```cs
public static GameObject CreatePhysicalObject(string name, Sprite sprite, Action<GameObject> afterSpawn)
{
    GameObject instance = ModAPI.CreatePhysicalObject(name, sprite);
    afterSpawn(instance);
    return instance;
}
```