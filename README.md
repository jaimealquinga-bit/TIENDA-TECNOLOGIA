# TIENDA-TECNOLOGIA
BUSCADOR DE PRODUCTOS TECNOLÓGICOS

<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>MI TIENDA JAIME ALQUINGA S.A</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
    
body {
  font-family: Arial, sans-serif;
  margin: 0;
  background: #f2f2f2;
}

header {
  background: white;
  padding: 15px;
  text-align: center;
  box-shadow: 0 2px 6px rgba(0,0,0,.2);
  position: sticky;
  top: 0;
}

.search-form {
  display: flex;
  justify-content: center;
  gap: 10px;
  flex-wrap: wrap;
}

.search-form input {
  padding: 8px;
  width: 250px;
}

.search-form button {
  padding: 8px 12px;
  cursor: pointer;
}

main {
  padding: 20px;
}

h2 {
  margin-top: 40px;
}

.products-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 15px;
}

.product-card {
  background: white;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 2px 6px rgba(0,0,0,.2);
  position: relative;
}

.product-card img {
  width: 100%;
  height: 150px;
  object-fit: cover;
}

.product-info {
  padding: 10px;
}

.price {
  font-weight: bold;
  color: green;
  text-align: right;
}

.discount {
  position: absolute;
  top: 8px;
  right: 8px;
  background: red;
  color: white;
  padding: 4px 6px;
  font-size: 12px;
  border-radius: 4px;
}
</style>
</head>

<body>

<header>
  <h1>MI TIENDA TECNOLÓGICA JAIME ALQUINGA S.A</h1>
  <form class="search-form" id="searchForm">
    <input type="text" id="searchInput" placeholder="Buscar producto">
    <button type="submit"><strong>BUSCAR</strong></button>
    <button type="reset"><strong>LIMPIAR</strong></button>
  </form>
</header>

<main>
<h2><strong>¡APROVECHA ALGUNOS PRODUCTOS EN PROMOCIÓN POR TODO EL MES DE ENERO!</strong></h2>

<h2><strong>PRODUCTOS</strong></h2>
<div class="products-grid" id="all"></div>

<h2><strong>PRODUCTOS CON DESCUENTO DEL 12% </strong></h2>
<div class="products-grid" id="discount"></div>

<h2><strong>VALORES SUPERIORES A $500</strong></h2>
<div class="products-grid" id="price500"></div>

</main>

<script>
const products = [
  {name:"Laptop HP", price:1300.99, discount:0.12, img:"img/LAPTOP HP.jpg"},
  {name:"Laptop Dell", price:850.99, discount:0.12, img:"img/LAPTOP DELL.jpg"},
  {name:"Smartphone Samsung", price:629.99, discount:0.12, img:"img/SMARTHPHONE SAMSUMG.jpg"},
  {name:"iPhone", price:649.99, discount:0, img:"img/I PHONE.jpg"},
  {name:"Tablet iPad", price:689.99, discount:0.12, img:"img/TABLET I PAD.jpg"},
  {name:"Monitor LG ¡Producto en promoción!", price:399.99, discount:0, img:"img/MONITOR LG.jpg"},
  {name:"Monitor Samsung ¡Producto en promoción!", price:789.99, discount:0, img:"img/MONITOR SAMSUNG.jpg"},
  {name:"Teclado Mecánico", price:120.99, discount:0, img:"img/TECLADO MANUAL.jpg"},
  {name:"Mouse Gamer", price:99.99, discount:0, img:"img/MOUSE GAMER.jpg"},
  {name:"Impresora", price:279.99, discount:0, img:"img/IMPRESORA.jpg"},
  {name:"PlayStation 5 ¡Producto en promoción!", price:529.99, discount:0, img:"img/PLAYSTATION 5.jpg"},
  {name:"Xbox Series X", price:399.99, discount:0.12, img:"img/X BOX.jpg"},
  {name:"Cámara Canon ¡Producto en promoción!", price:1000, discount:0, img:"img/CAMARA CANON.jpg"},
  {name:"Audífonos Sony", price:439.99, discount:0, img:"img/AUDIFONOS SONY.jpg"},
  {name:"Router WiFi ¡Producto en promoción!", price:199.99, discount:0, img:"img/ROUTER WIFI.jpg"},
  {name:"Disco SSD ¡Producto en promoción!", price:219.99, discount:0, img:"img/DISCO SSD.jpg"},
  {name:"Smart TV", price:1440, discount:0.12, img:"img/SMART TV.jpg"},
  {name:"Proyector", price:678.99, discount:0, img:"img/PROYECTOR.jpg"},
  {name:"Smartwatch ¡Producto en promoción!", price:299.99, discount:0, img:"img/SMARTWATCH.jpg"},
  {name:"Cargador USB-C", price:15, discount:0, img:"img/Cargador USB-C.jpg"}
];

function render(list, container){
  container.innerHTML = "";
  list.forEach(p=>{
    container.innerHTML += `
      <div class="product-card">
        ${p.discount===0.12?'<div class="discount">12%</div>':''}
        <img src="${p.img}" alt="${p.name}">
        <div class="product-info">
          <h3>${p.name}</h3>
          <div class="price">$${p.price}</div>
        </div>
      </div>`;
  });
}

const all = document.getElementById("all");
const discount = document.getElementById("discount");
const price500 = document.getElementById("price500");

render(products, all);
render(products.filter(p=>p.discount===0.12), discount);
render(products.filter(p=>p.price>500), price500);

searchForm.addEventListener("submit", e=>{
  e.preventDefault();
  render(products.filter(p=>p.name.toLowerCase().includes(searchInput.value.toLowerCase())), all);
});

searchForm.addEventListener("reset", ()=>render(products, all));
</script>

</body>
</html>
