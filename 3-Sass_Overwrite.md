<a name="german"></a>[[English Version](#english)]
## Sass / Overwrite

### Sass Ordner
In diesem Git Repo findet man zwei Ordner. Der eine ist der Sass Ordner mit allen Partials, die ich verwendet habe. Wenn du mehr als das ändern willst, was im Overwrite ist, lädst du dir diesen am Besten herunter und baust dir die CSS einfach noch einmal neu.
Für all mein Sass gilt, dass keine Prefixe vorhanden sind, weil ich Autoprefixer verwende und das auch jedem empfehle.
Wenn du mit dem Sass Order rumspielst, geh ich davon aus, dass ich dir das nicht weiter erklären musst.
Sonst guck einfach mal, bei der Anleitung für den Overwrite rein, die nun folgt.

### Overwrite
Okay, die Overwrites sind grundsätzlich files bei denen du bloss die Sass Variabeln ändern musst. Dann generierts du daraus CSS und fügst sie im Template Code unterhalb des CSS-Blocks ein, der momentan da steht. Damit überschreibst du die Styles, die per default drin sind.

Für die Generierung des CSS, gibt es Online verschiedene Tools. [CodePen](http://codepen.io) bietet neben Sass auch die Möglichkeit, Autoprefixer zu verwenden. Ansonsten kann man auch eine Kombination aus [SassMeister](http://sassmeister.com) und [Autoprefixer Online](http://autoprefixer.github.io/) verwenden.

Es gibt zwei Files, der eine ist etwas ausführlicher, als der andere. Gib einfach deine Variablen ein, compilen, autoprefixen und dann in den Code rein damit.

---

<a name="english"></a>[[Deutsche Version](#german)]
## Sass / Overwrite

### Sass Folder
In this Repo you will find two directories. One of them is the Sass folder I used to create the CSS for the template. If you want to change more than what you can using the Overwrites, you can download this folder and play with it.
A rule for my Sass is, that you won't find any prefixes in there. Because I use Autoprefixer and want all of you out there to do so too.
If you play with my Sass, I suppose you know how it works. Still read on if you like.

### Overwrite
So basically the overwrites are Sass files, created so that you only have to change some variable values. You compile the CSS out of that and place it below the current CSS found in the template, to overwrite the current styles. 

For Compilation, there are a few different online tools. There's [CodePen](http://codepen.io) that has Autoprefixer as a built-in option. Otherwise you can also use a combination of [SassMeister](http://sassmeister.com) and [Autoprefixer Online](http://autoprefixer.github.io/).

There are two files. One of them has a few more variables than the other. So just change the variables, compile, autoprefix and plopp it into the Source Code of the theme. Good to go.
