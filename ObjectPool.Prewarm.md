# [ObjectPool][1].Prewarm

public static void **Prewarm**([GameObject][2] **original**, int **numObjs**);

## Parameters
<table>
    <tr>
        <td><b>original</b></td>
        <td>The existing GameObject that you've made a pool from.</td>
    </tr>
    <tr>
        <td><b>numObjs</b></td>
        <td>The number of deactivated clones of original you wish to add to the pool.</td>
    </tr>
</table>

## Description
Add the specified number of deactivated GameObjects to the pool made from original.

[1]: https://github.com/cablay/ObjectPool/wiki/ObjectPool
[2]: https://docs.unity3d.com/ScriptReference/GameObject.html