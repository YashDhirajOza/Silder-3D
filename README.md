# 3D image carousel in pure CSS

Ten dragons fly in a circle around a samurai. The whole 3D ring is CSS, and no 3D library is used.

**[Watch it turn](https://yashdhirajoza.github.io/Silder-3D/)**

The trick is one custom property for each picture:

```html
<div class="slider" style="--quantity: 10">
  <div class="item" style="--position: 1"><img src="images/dragon_1.jpg"></div>
```

CSS turns `--position` into an angle, pushes the picture outwards, and one animation rotates the ring. To add pictures, add items and change `--quantity`.

`script.js` only fades in the second section while you scroll.

---

By [Yash Oza](https://yash-oza.vercel.app), data science student in Ahmedabad. More: [projects](https://yash-oza.vercel.app/projects/) · [GitHub](https://github.com/YashDhirajOza)
