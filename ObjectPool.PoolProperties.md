# [ObjectPool][1].PoolProperties
enumeration

## Description
Pool properties that can be queried. Used for [ObjectPool.GetProperties][2].

## Variables
<table>
    <tr>
        <td><b>ActiveObjects</b></td>
        <td>Number of active (spawned) objects for a pool.</td>
    </tr>
    <tr>
        <td><b>DestroyOnLoad</b></td>
        <td>Whether a pool is set to DontDestroyOnLoad or not.</td>
    </tr>
    <tr>
        <td><b>InactiveObjects</b></td>
        <td>Number of inactive(despawned) objects for a pool.</td>
    </tr>
    <tr>
        <td><b>MaxSize</b></td>
        <td>The maximum number of objects for a pool.</td>
    </tr>
</table>

[1]: https://github.com/cablay/ObjectPool/wiki/ObjectPool
[2]: https://github.com/cablay/ObjectPool/wiki/ObjectPool.GetProperty