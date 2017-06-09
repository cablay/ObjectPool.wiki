# [ObjectPool][1].Spawn

public static GameObject **Spawn**([GameObject][2] **original**);  
public static GameObject **Spawn**([GameObject][2] **original**, [Transform][3] **parent**);  
public static GameObject **Spawn**([GameObject][2] **original**, [Transform][3] **parent**, bool **instantiateInWorldSpace**);  
public static GameObject **Spawn**([GameObject][2] **original**, [Vector3][4] **position**, [Quaternion][5] **rotation**);  
public static GameObject **Spawn**([GameObject][2] **original**, [Vector3][4] **position**, [Quaternion][5] **rotation**, [Transform][3] **parent**);

## Parameters
<table>
    <tr>
        <td><b>original</b></td>
        <td>The existing GameObject that you want to spawn a clone of from a pool.</td>
    </tr>
    <tr>
        <td><b>position</b></td>
        <td>Position for the new GameObject.</td>
    </tr>
    <tr>
        <td><b>rotation</b></td>
        <td>Orientation of the new GameObject.</td>
    </tr>
    <tr>
        <td><b>parent</b></td>
        <td>Parent that will be assigned to the spawned GameObject.</td>
    </tr>
    <tr>
        <td><b>spawnInWorldSpace</b></td>
        <td>Pass true when assigning a parent GameObject to maintain the world position of original, instead of setting its position relative to the new parent. Pass false to set the GameObject's position relative to its new parent.</td>
    </tr>
</table>

## Description
Returns a spawned clone of the GameObject original from a pool. If no pool exists for original one is created.

# 

public static T **Spawn**(T **original**);  
public static T **Spawn**(T **original**, [Transform][3] **parent**);  
public static T **Spawn**(T **original**, [Transform][3] **parent**, bool **instantiateInWorldSpace**);  
public static T **Spawn**(T **original**, [Vector3][4] **position**, [Quaternion][5] **rotation**);  
public static T **Spawn**(T **original**, [Vector3][4] **position**, [Quaternion][5] **rotation**, [Transform][3] **parent**);

## Parameters
<table>
    <tr>
        <td><b>original</b></td>
        <td>The existing Component attached to a GameObject that you want to spawn a clone of from a pool.</td>
    </tr>
</table>

## Description
Returns a Component attached to a spawned clone of the GameObject with Component original from a pool. If no pool exists for original one is created.

[1]: https://github.com/cablay/ObjectPool/wiki/ObjectPool
[2]: https://docs.unity3d.com/ScriptReference/GameObject.html
[3]: https://docs.unity3d.com/ScriptReference/Transform.html
[4]: https://docs.unity3d.com/ScriptReference/Vector3.html
[5]: https://docs.unity3d.com/ScriptReference/Quaternion.html