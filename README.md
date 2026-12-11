
body {
    font-family: Arial, sans-serif;
    margin: 0;
    background: #eaf7ff;
    text-align: center;
}

header {
    background: #87ceeb;
    padding: 25px;
    color: white;
}

nav {
    background: #2196d2;
    padding: 15px;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 15px;
    font-weight: bold;
}

h2 {
    color: #168acb;
    margin-top: 30px;
}

.products {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 25px;
    padding: 20px;
}

.card {
    background: white;
    width: 220px;
    padding: 15px;
    border-radius: 12px;
    box-shadow: 0 3px 10px #b5d9ed;
}

.card img {
    width: 100%;
    border-radius: 10px;
}

button {
    background: #2196d2;
    color: white;
    border: none;
    padding: 10px 18px;
    border-radius: 8px;
    cursor: pointer;
}

button:hover {
    background: #0875ae;
}

#cart {
    background: white;
    margin: 30px auto;
    padding: 25px;
    max-width: 500px;
    border-radius: 15px;
}

#cartItems {
    list-style: none;
    padding: 0;
}

#cartItems li {
    padding: 8px;
    border-bottom: 1px solid #ddd;
}

footer {
    background: #87ceeb;
    color: white;
    padding: 15px;
    margin-top: 30px;
}
