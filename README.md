<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <title>Meu Blog Tech</title>

    <style>
        main {
            display: block;
        }

        article {
            display: flex;
            gap: 20px;
            margin-bottom: 30px;
            align-items: flex-start;
        }

        img {
            width: 200px;
            border-radius: 8px;
        }

        button {
            margin-right: 10px;
            padding: 5px 10px;
            cursor: pointer;
        }
    </style>
</head>

<body>

<main>

    <!-- POST 1 -->
    <article>
        <img src="imagem-blog.png"
        alt="Logotipo conceitual de tecnologia e educação">

        <div>
            <h2>Meu primeiro post</h2>
            <p class="artigo-autor">Por: Marcelo Paludetto</p>
            <p>Boas-vindas ao meu novo blog! Aqui vou compartilhar dicas de programação e curiosidades da área de tecnologia.</p>

            <button>👍 <span>0</span></button>
            <button>🔁 <span>0</span></button>
        </div>
    </article>

    <!-- POST 2 -->
    <article>
        <img src="imagem-blog.png"
        alt="Logotipo conceitual de tecnologia e educação">

        <div>
            <h2>Segundo post do blog</h2>
            <p class="artigo-autor">Por: Marcelo Paludetto</p>
            <p>Esse é o segundo post do meu blog! Aqui continuo compartilhando aprendizados e novidades sobre tecnologia.</p>

            <button>👍 <span>0</span></button>
            <button>🔁 <span>0</span></button>
        </div>
    </article>

</main>

</body>
</html>
