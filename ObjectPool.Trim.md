# [ObjectPool][1].Trim

public static void **Trim**([GameObject][2] **original**);

## Parameters
<table>
    <tr>
        <td><b>original</b></td>
        <td>The existing GameObject that you've made a pool from.</td>
    </tr>
</table>

## Description
Sets the capacity of the underlying container for the pool made from original to the number of GameObjects currently in the pool, if that number is less than a threshold value.

[1]: https://github.com/cablay/ObjectPool/wiki/ObjectPool
[2]: https://docs.unity3d.com/ScriptReference/GameObject.html