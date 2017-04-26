# [ObjectPool][1].Despawn

public static void **Despawn**([GameObject][2] **obj**, float **t** = 0.0F);

## Parameters
<table>
    <tr>
        <td><b>obj</b></td>
        <td>The object to despawn.</td>
    </tr>
    <tr>
        <td><b>t</b></td>
        <td>The optional amount of time to delay before despawning the object.</td>
    </tr>
</table>

## Description
Returns an object to the pool target.

---
public static void **Despawn**([Component][3] **obj**, float **t** = 0.0F);

## Parameters
<table>
    <tr>
        <td><b>obj</b></td>
        <td>The component attached to the object to despawn.</td>
    </tr>
    <tr>
        <td><b>t</b></td>
        <td>The optional amount of time to delay before despawning the object.</td>
    </tr>
</table>

## Description
Returns the object a component is attached to to the pool target.

[1]: https://github.com/cablay/ObjectPool/wiki/ObjectPool
[2]: https://docs.unity3d.com/ScriptReference/GameObject.html
[3]: https://docs.unity3d.com/ScriptReference/Component.html