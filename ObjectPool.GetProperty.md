# [ObjectPool][1].GetProperty

public static void **GetProperty**([GameObject][2] **original**, [PoolProperties][3] **property**);

## Parameters
<table>
    <tr>
        <td><b>original</b></td>
        <td>The existing GameObject that you've made a pool from.</td>
    </tr>
    <tr>
        <td><b>property</b></td>
        <td>An property of the pool made from original.</td>
    </tr>
</table>

## Description
Returns an integer representing the value of the requested property of the pool made from original.  
Returns null if invalid arguments are used.

[1]: https://github.com/cablay/ObjectPool/wiki/ObjectPool
[2]: https://docs.unity3d.com/ScriptReference/GameObject.html
[3]: https://github.com/cablay/ObjectPool/wiki/ObjectPool.PoolProperties