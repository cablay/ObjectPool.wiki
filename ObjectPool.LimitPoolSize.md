# [ObjectPool][1].LimitPoolSize

public static void **LimitPoolSize**([GameObject][2] **original**, int **maxSize**);

## Parameters
<table>
    <tr>
        <td><b>original</b></td>
        <td>The existing GameObject that you've made a pool from.</td>
    </tr>
    <tr>
        <td><b>maxSize</b></td>
        <td>The maximum number of objects, active and inactive, in your pool.</td>
    </tr>
</table>

## Description
Limits the total number of objects, active and inactive, associated with the pool made from original.

[1]: https://github.com/cablay/ObjectPool/wiki/ObjectPool
[2]: https://docs.unity3d.com/ScriptReference/GameObject.html