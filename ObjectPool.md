# ObjectPool
class

## Description
A static class for all pooling operations.

## Enumerations
<table>
    <tr>
        <td><a href="https://github.com/cablay/ObjectPool/wiki/ObjectPool.PoolProperties">PoolProperties</a></td>
        <td>Pool properties that can be queried.</td>
    </tr>
</table>

## Static Variables
<table>
    <tr>
        <td><a href="https://github.com/cablay/ObjectPool/wiki/ObjectPool.defaultMaxPoolSize">defaultMaxPoolSize</a></td>
        <td>Default max size for all new pools created.</td>
    </tr>
    <tr>
        <td><a href="https://github.com/cablay/ObjectPool/wiki/ObjectPool.logger">logger</a></td>
        <td>Logger used by ObjectPool and its associated classes.</td>
    </tr>
</table>

## Static Functions
<table>
<tr>
        <td><a href="https://github.com/cablay/ObjectPool/wiki/ObjectPool.Despawn">Despawn</a></td>
        <td>Returns an object to the pool target.</td>
    </tr>
    <tr>
        <td><a href="https://github.com/cablay/ObjectPool/wiki/ObjectPool.DespawnPool">DespawnPool</a></td>
        <td>Returns all spawned objects to the pool target.</td>
    </tr>
    <tr>
        <td><a href="https://github.com/cablay/ObjectPool/wiki/ObjectPool.DestroyPool">DestroyPool</a></td>
        <td>Removes the pool target.</td>
    </tr>
    <tr>
        <td><a href="https://github.com/cablay/ObjectPool/wiki/ObjectPool.DoDestroyOnLoad">DoDestroyOnLoad</a></td>
        <td>Makes the pool target be destroyed automatically when loading a new scene.</td>
    </tr>
    <tr>
        <td><a href="https://github.com/cablay/ObjectPool/wiki/ObjectPool.DontDestroyOnLoad">DontDestroyOnLoad</a></td>
        <td>Makes the pool target not be destroyed automatically when loading a new scene.</td>
    </tr>
    <tr>
        <td><a href="https://github.com/cablay/ObjectPool/wiki/ObjectPool.GetProperty">GetProperty</a></td>
        <td>Returns an integer representing the value of the requested property of a pool.</td>
    </tr>
    <tr>
        <td><a href="https://github.com/cablay/ObjectPool/wiki/ObjectPool.LimitPoolSize">LimitPoolSize</a></td>
        <td>Limits the total number of objects in a pool.</td>
    </tr>
    <tr>
        <td><a href="https://github.com/cablay/ObjectPool/wiki/ObjectPool.Prewarm">Prewarm</a></td>
        <td>Add the specified number of object clones to the pool target.</td>
    </tr>
    <tr>
        <td><a href="https://github.com/cablay/ObjectPool/wiki/ObjectPool.Spawn">Spawn</a></td>
        <td>Returns an available object from the pool target or clones a new one if necessary.</td>
    </tr>
    <tr>
        <td><a href="https://github.com/cablay/ObjectPool/wiki/ObjectPool.Trim">Trim</a></td>
        <td>Sets the pool target's underlying container capacity to the actual number of elements in the pool.</td>
    </tr>
</table>
