# 生成图片
## 逼真场景
对于逼真的图片，请使用摄影术语。提及拍摄角度、镜头类型、光线和细节，引导模型生成逼真的效果。
```markdown
A photorealistic [shot type] of [subject], [action or expression], set in
[environment]. The scene is illuminated by [lighting description], creating
a [mood] atmosphere. Captured with a [camera/lens details], emphasizing
[key textures and details]. The image should be in a [aspect ratio] format.
```
## 风格化插画和贴纸
如需创建贴纸、图标或素材资源，请明确说明样式并要求使用透明背景。
```markdown
A [style] sticker of a [subject], featuring [key characteristics] and a
[color palette]. The design should have [line style] and [shading style].
The background must be transparent.
```
## 图片中的文字准确无误
Gemini 在呈现文本方面表现出色。清楚说明文字、字体样式（描述性）和整体设计。使用 Gemini 3 Pro Image 预览版制作专业资源。
```mardown
Create a [image type] for [brand/concept] with the text "[text to render]"
in a [font style]. The design should be [style description], with a
[color scheme].
```
## 产品模型和商业摄影
非常适合为电子商务、广告或品牌宣传制作清晰专业的商品照片。
```markdown
A high-resolution, studio-lit product photograph of a [product description]
on a [background surface/description]. The lighting is a [lighting setup,
e.g., three-point softbox setup] to [lighting purpose]. The camera angle is
a [angle type] to showcase [specific feature]. Ultra-realistic, with sharp
focus on [key detail]. [Aspect ratio].
```
## 极简风格和负空间设计
非常适合用于创建网站、演示或营销材料的背景，以便在其中叠加文字。
```markdown
A minimalist composition featuring a single [subject] positioned in the
[bottom-right/top-left/etc.] of the frame. The background is a vast, empty
[color] canvas, creating significant negative space. Soft, subtle lighting.
[Aspect ratio].
```
## 连续艺术（漫画分格 / 故事板）
以角色一致性和场景描述为基础，创建用于视觉叙事的面板。为了确保文本准确性和故事讲述能力，这些提示最适合搭配 Gemini 3 Pro Image 预览版使用。
```markdown
Make a 3 panel comic in a [style]. Put the character in a [type of scene].
```
## 使用 Google 搜索建立依据
使用 Google 搜索根据最新信息或实时信息生成图片。 这对于新闻、天气和其他时效性主题非常有用。
```markdown
Make a simple but stylish graphic of last night's Arsenal game in the Champion's League
```
# 修改图片
## 添加和移除元素
提供图片并描述您的更改。模型将与原始图片的风格、光照和透视效果保持一致。
```
Using the provided image of [subject], please [add/remove/modify] [element]
to/from the scene. Ensure the change is [description of how the change should
integrate].
```
## 局部重绘（语义遮盖）
通过对话定义“蒙版”，以修改图片的特定部分，同时保持其余部分不变。
```markdown
Using the provided image, change only the [specific element] to [new
element/description]. Keep everything else in the image exactly the same,
preserving the original style, lighting, and composition.
```
## 风格迁移
提供一张图片，并让模型以不同的艺术风格重新创作其内容。
```
Transform the provided photograph of [subject] into the artistic style of [artist/art style]. Preserve the original composition but render it with [description of stylistic elements].
```
## 高级合成：组合多张图片
提供多张图片作为上下文，以创建新的合成场景。这非常适合制作产品模型或创意拼贴画。
```
Create a new image by combining the elements from the provided images. Take
the [element from image 1] and place it with/on the [element from image 2].
The final image should be a [description of the final scene].
```
## 高保真细节保留
为确保在修改过程中保留关键细节（例如面部或徽标），请在修改请求中详细描述这些细节。
```
Using the provided images, place [element from image 2] onto [element from
image 1]. Ensure that the features of [element from image 1] remain
completely unchanged. The added element should [description of how the
element should integrate].
```
## 让事物焕发活力
上传草图或简笔画，然后让模型将其优化为成品图片
```
Turn this rough [medium] sketch of a [subject] into a [style description]
photo. Keep the [specific features] from the sketch but add [new details/materials].
```
## 字符一致性：360 度全景
您可以迭代提示不同的角度，从而生成角色的 360 度视图。为获得最佳效果，请在后续提示中添加之前生成的图片，以保持一致性。对于复杂的姿势，请添加所需姿势的参考图片。
```
A studio portrait of [person] against [background], [looking forward/in profile looking right/etc.]
```
# Best Choice
如需将搜索结果从“好”提升到“出色”，请将以下专业策略融入您的工作流程。
- **具体化**：您提供的信息越详细，对输出结果的掌控程度就越高。与其使用“奇幻盔甲”，不如具体描述：“华丽的精灵板甲，蚀刻着银叶图案，带有高领和猎鹰翅膀形状的肩甲。”
- **提供上下文和意图**：说明图片的用途。模型对上下文的理解会影响最终输出。例如，“为高端极简护肤品牌设计徽标”的效果要好于“设计徽标”。
- **迭代和优化**：不要指望第一次尝试就能生成完美的图片。利用模型的对话特性进行小幅更改。使用后续提示，例如“这很棒，但你能让光线更暖一些吗？”或“保持所有内容不变，但让角色的表情更严肃一些。”
- **使用分步指令**：对于包含许多元素的复杂场景，请将提示拆分为多个步骤。“首先，创建一个宁静、薄雾弥漫的黎明森林的背景。然后，在前景中添加一个长满苔藓的古老石制祭坛。最后，将一把发光的剑放在祭坛顶部。”
- **使用“语义负面提示”**：不要说“没有汽车”，而是通过说“一条没有交通迹象的空旷、荒凉的街道”来正面描述所需的场景。
- **控制镜头**：使用摄影和电影语言来控制构图。例如wide-angle shot、macro shot、low-angle perspective等字词。