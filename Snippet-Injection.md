Often you want to inject HTML snippets into sharing pages. Most analytics providers, comment services will give you an HTML snippet and ask you to add it to every page on your site. Notea lets you to inject HTML snippets into **at the end of the `</article>` tag** on the sharing page.


## A simple example

Injection             |  Result
:-------------------------:|:-------------------------:
![image](https://user-images.githubusercontent.com/7565692/120911988-2b736200-c6be-11eb-9c99-938cd75fbfdb.png)|![image](https://user-images.githubusercontent.com/7565692/120911982-1dbddc80-c6be-11eb-8614-40067bbe9061.png)



## Use tailwindcss

The tailwindcss is a CSS framework. You can use it, or write your own style.
Injection             |  Result
:-------------------------:|:-------------------------:
![image](https://user-images.githubusercontent.com/7565692/120912021-67a6c280-c6be-11eb-9575-ca8cc8160fe9.png)|![image](https://user-images.githubusercontent.com/7565692/120912022-6b3a4980-c6be-11eb-9ba6-fa458cfa5d5f.png)

## Built-in variables

You can get the variables of the current sharing page and provide them to third-party plugins.

Injection             |  Result
:-------------------------:|:-------------------------:
![image](https://user-images.githubusercontent.com/7565692/120912284-6a0a1c00-c6c0-11eb-84ae-17d0e36120de.png)|![image](https://user-images.githubusercontent.com/7565692/120912289-75f5de00-c6c0-11eb-9c30-af5e84f6e2dd.png)

Available variables: `id`, `title`, `pid`, `content`, `date`, `deleted`, `shared`, `pinned`, `url`
