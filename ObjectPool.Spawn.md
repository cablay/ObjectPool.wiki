# [ObjectPool][1].Spawn

public static void **Spawn**([GameObject][2] **original**);  
public static Object **Spawn**([GameObject][2] **original**, [Transform][3] **parent**);  
public static Object **Spawn**([GameObject][2] **original**, [Transform][3] **parent**, bool **instantiateInWorldSpace**);  
public static Object **Spawn**([GameObject][2] **original**, [Vector3][4] **position**, [Quaternion][5] **rotation**);  
public static Object **Spawn**([GameObject][2] **original**, [Vector3][4] **position**, [Quaternion][5] **rotation**, [Transform][3] **parent**);

## Parameters
<table>
    <tr>
        <td><b>original</b></td>
        <td>The existing GameObject that you want to spawn a clone of from a pool.</td>
    </tr>
    <tr>
        <td><b>t</b></td>
        <td>The optional amount of time to delay before despawning the object.</td>
    </tr>
</table>

## Description
Despawns a pooled GameObject, deactivating it and returning it to the pool.

[1]: https://github.com/cablay/ObjectPool/wiki/ObjectPool
[2]: https://docs.unity3d.com/ScriptReference/GameObject.html
[3]: https://docs.unity3d.com/ScriptReference/Transform.html
[4]: https://docs.unity3d.com/ScriptReference/Vector3.html
[5]: https://docs.unity3d.com/ScriptReference/Quaternion.html