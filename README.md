<div align="center">

# A Little Winter Magic

**星星邮差 · A letter from the 22nd century**

**[点亮圣诞树 · Play the story](https://winter-star-post.evelovesleep.chatgpt.site/)**　 ·　[下载模板 · Download ZIP](https://github.com/evelovesleep-bit/a-little-winter-magic/archive/refs/heads/main.zip)

<a href="https://winter-star-post.evelovesleep.chatgpt.site/"><img src="winter.webp" alt="A gold particle tree slowly turns in the snow above a distant city" width="760"></a>

*点亮树顶的星星，看看谁比你先许了愿。*

*Touch the star. Someone made a wish before you did.*

</div>

## 写一封自己的圣诞信

1. 把项目下载到电脑，解压后双击 [index.html](index.html)。请让 [config.js](config.js) 和网页留在同一个文件夹。
2. 点树顶的星星，和邮差聊两句。你可以在心里许愿，网页不会请你打出来。拖动可以转动树身，轻点可以让星尘散开或聚合。右上角可以切换两种夜色。
3. 用文本编辑器打开 [config.js](config.js)，只改引号里的内容，保存为 UTF-8，刷新网页。把寄件人从「星星邮差」换成自己的署名，揭晓愿望时，邮差就会替你送信。

| 字段 | 用途 | 示例 |
| --- | --- | --- |
| `recipient` | 收件人 | 每次都把围巾借给我的人 |
| `sender` | 寄件人 | 你的冬日搭子 |
| `wish` | 打开礼物时读到的心愿 | 希望今年下第一场雪的时候，我们都刚好有空。 |
| `gift` | 投递单上的礼物 | 一杯热可可 |
| `location` | 可选的领取提示，留空就不显示 | 看看树下那只红袜子 |

发布时，把 `index.html`、`config.js`、`LICENSE` 和 `Cormorant-OFL.txt` 一起放到静态网站的根目录。**任何能打开网页的人都能读取配置**，请把私人地址、联系方式和取件密码留在页面之外。需要限制读者时，请给网站本身设置访问权限。

## Make a card of your own

Download the project, unzip it and open [index.html](index.html) in a browser. The story is in Simplified Chinese. Drag to rotate the tree, tap to scatter or gather its lights, then touch the star to meet the courier. Use the top-right controls or press **B** to switch skies. **Esc** closes the dialogue.

Edit the quoted values in [config.js](config.js), save as UTF-8 and reload. Set `recipient` and `sender` to the names on the envelope. Write a short `wish` and name the `gift`. Leave `location` empty to hide the pickup hint. With a custom sender, the star delivers your wish on your behalf.

To host the card, keep both web files and both license notices together in a static website’s root directory. Anyone with page access can read the configuration. Keep private details out of it and restrict site access separately if needed.

## How the lights work

JavaScript places the lights along curved branches and a spiral, then animates them with WebGL or a 2D canvas fallback. The skyline and snow use Canvas 2D. The courier is drawn in inline SVG. The card runs offline without a build step, camera access or analytics. The animated illustration above is rendered from the same particle system.

## Credits

The original code and illustrations are covered by the [MIT License](LICENSE). The final greeting uses outlines from Cormorant Garamond by the Cormorant Project Authors. Its [SIL Open Font License](Cormorant-OFL.txt) is included.
