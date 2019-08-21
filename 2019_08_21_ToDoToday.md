
## Cool to learn
Acces code: https://github.com/EloiStree/2019_08_06_HelloTechnifutur
- [ ] Deal with Quaternion 
- [ ] Some function 
  - [ ] InverseTransfrom
- [ ] Recentre your axis 
- [ ] Quaternion != Commutatif
## Rotatoin the basic
- Cool link
  - [Learn what is the Quaternion](https://eater.net/quaternions/)

- Rotation
   - [Matrix](https://www.youtube.com/watch?v=RqZH-7hlI48)
   - [Euler & Gimbal Lock](https://www.youtube.com/watch?v=zc8b2Jo7mno)
      - Curved Rotation: https://youtu.be/zc8b2Jo7mno?t=189
      - Locked axis: https://youtu.be/zc8b2Jo7mno?t=274
      - Gimbal lock: https://youtu.be/zc8b2Jo7mno?t=408
   - [Quaternion](https://www.youtube.com/watch?v=3BR8tK-LuB0)
   - [Playlist](https://youtu.be/RqZH-7hlI48?list=PLFAQMlaJo92LC1kmQL8qYWyeS4lxiWZY0)
- Quaternion Utility
   - [Quaternion.identify](https://docs.unity3d.com/ScriptReference/Quaternion-identity.html)
   - [Euler()](https://docs.unity3d.com/ScriptReference/Quaternion.Euler.html)
   - [Angle()](https://docs.unity3d.com/ScriptReference/Quaternion.Angle.html)
   - [Dot()](https://docs.unity3d.com/ScriptReference/Quaternion.Dot.html)
   - [Cross()](https://docs.unity3d.com/ScriptReference/Vector3.Cross.html)
   - [FromToRotation()](https://docs.unity3d.com/ScriptReference/Quaternion.FromToRotation.html)
   - [Lerp()](https://docs.unity3d.com/ScriptReference/Quaternion.Lerp.html)
   - [Inverse()](https://docs.unity3d.com/ScriptReference/Quaternion.Inverse.html)
   - [LookRotation()](https://docs.unity3d.com/ScriptReference/Quaternion.LookRotation.html)
- Classic
  - Transform.Rotate()
  - Transform.forward
  - [Quaternion * DirectionVector](https://answers.unity.com/questions/186252/multiply-quaternion-by-vector.html) 
- Transform Utility
  - [Transform.LookAt](https://docs.unity3d.com/ScriptReference/Transform.LookAt.html)
  - [TransfomrPoint](https://docs.unity3d.com/ScriptReference/Transform.TransformPoint.html)
  - [Transform.InverseTransformDirection](https://docs.unity3d.com/ScriptReference/Transform.InverseTransformDirection.html)
  - [Transform.InverseTransformPoint](https://docs.unity3d.com/ScriptReference/Transform.InverseTransformPoint.html) 

- Cross product [Wiki](https://fr.wikipedia.org/wiki/Produit_vectoriel) [Unity](https://docs.unity3d.com/ScriptReference/Vector3.Cross.html)
- Dot product [Wiki](https://en.wikipedia.org/wiki/Dot_product) [Unity](https://docs.unity3d.com/ScriptReference/Vector3.Dot.html)


## Additional
- [Layer belong to layer mask](https://answers.unity.com/questions/50279/check-if-layer-is-in-layermask.html)
  - layermask == (layermask | (1 << layer))
``` cs
//https://answers.unity.com/questions/50279/check-if-layer-is-in-layermask.html
    public static bool IsInLayerMask(int layer, LayerMask layermask)
    {
        return layermask == (layermask | (1 << layer));
    }

```
