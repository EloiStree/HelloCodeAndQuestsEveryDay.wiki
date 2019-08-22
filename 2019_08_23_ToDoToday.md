- Store
  - Itch.io]()
  - Google Play
  - Side Quest
    - [How to publish]()
  - Oculus Store
- Set the quest as Developer mode
- [Sideload with ADB](https://github.com/EloiStree/CodeAndQuestsEveryDay/issues/10)
- [How to record video](https://github.com/EloiStree/CodeAndQuestsEveryDay/issues/25)
## How to publish on Side Quest


# Next
- Interface vs Inheritance vs Modular Inheritance
- Tag vs Layer vs TagScript

## reminder
- [Layer belong to layer mask](https://answers.unity.com/questions/50279/check-if-layer-is-in-layermask.html)
  - layermask == (layermask | (1 << layer))
``` cs
//https://answers.unity.com/questions/50279/check-if-layer-is-in-layermask.html
    public static bool IsInLayerMask(int layer, LayerMask layermask)
    {
        return layermask == (layermask | (1 << layer));
    }

```