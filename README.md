# Gwyntoria Bestiary · 格温托利亚异兽志

*A living bestiary of tiny familiars inhabiting your coding realm.*

城堡的抄写室里住着两只使魔。翻开图鉴，选一只陪你在 Codex 里写代码。

| [RyeoWoo](RyeoWoo/) · ITZY Chaeryeong | [KKengEE](KKengEE/) · ITZY Yeji |
| :---: | :---: |
| ![RyeoWoo 橘色小狐狸的动作预览](RyeoWoo/preview.gif) | ![KKengEE 灰白小猫的动作预览](KKengEE/preview.gif) |
| **巡夜的橘狐** · 夜里沿着书架巡视，尾巴尖亮得像一小簇烛火。 | **守卷的灰白猫** · 白天伏在羊皮卷上打盹，一听见羽毛笔刮纸就竖起耳朵。 |

## 用 gwyn 召唤

打开 [gwyn tool](https://github.com/gwyntoria/skills)，依次选择 **Pet → Install**，勾选使魔并确认。安装后在 Codex 中选择它。再次安装同一只使魔会替换原目录，请先备份自己的修改。

## 手动安装

打开上表中的角色目录，下载 `pet.json` 和同目录的 PNG 原图。按下方结构放置文件，保留文件名和大小写。若已设置 `CODEX_HOME`，请将 `~/.codex` 换成该路径。

```text
~/.codex/pets/
├── KKengEE/
│   ├── pet.json
│   └── KKengEE-v2.png
└── RyeoWoo/
    ├── pet.json
    └── RyeoWoo-v2.png
```

只需创建想安装的角色目录。`preview.gif` 仅供图鉴展示。

## References

RyeoWoo 和 KKengEE 姿势设计参考 [@yusuwu528(Threads)](https://www.threads.com/@yusuwu528?igshid=NTc4MTIwNjQ2YQ==) 老师的作品 [【指路】](https://www.threads.com/share/BAFDZWWAQA)。
