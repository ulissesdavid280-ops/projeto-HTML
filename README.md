<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<title>Livraria Full-Stack Ultimate</title>
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<style>
body{font-family:Arial;margin:0;padding:20px;background:linear-gradient(135deg,#5f9cff,#7f53ac);}
.container{max-width:1300px;margin:auto;background:white;padding:25px;border-radius:10px;box-shadow:0 10px 30px rgba(0,0,0,0.2);}
h1,h2,h3{text-align:center;margin-bottom:15px;}
input,select,textarea{width:100%;padding:10px;margin:8px 0;border-radius:6px;border:1px solid #ccc;}
button{padding:8px 12px;margin:4px;border:none;border-radius:6px;cursor:pointer;}
.add{background:#28a745;color:white;}
.cart{background:#007bff;color:white;}
.buy{background:#ff9800;color:white;}
.remove{background:#dc3545;color:white;}
.book{display:flex;align-items:center;background:#f4f4f4;padding:12px;margin:10px 0;border-radius:8px;}
.book img{width:100px;height:120px;object-fit:cover;margin-right:15px;border-radius:4px;}
#carrinho,#resumoPedido,#saldo,#dashboard{background:#fafafa;padding:10px;border-radius:8px;margin-bottom:10px;}
.flex{display:flex;gap:20px;}
.flex>div{flex:1;}
</style>
</head>
<body>
<div class="container">
<h1>📚 Livraria Full-Stack Ultimate</h1>

<h2>👤 Cliente</h2>
<input id="clienteNome" placeholder="Nome do cliente">
<input id="clienteEmail" placeholder="Email">
<input id="clienteEndereco" placeholder="Endereço">
<input id="clienteSaldo" type="number" placeholder="Saldo disponível (R$)">
<button class="add" onclick="registrarCliente()">Registrar Cliente</button>
<p id="msg"></p>
<div id="saldo"></div>

<hr>

<h2>📖 Catálogo de Livros</h2>
<div id="catalogo"></div>

<hr>

<div class="flex">
<div>
<h2>🛒 Carrinho</h2>
<div id="carrinho"></div>
<h3>💳 Pagamento</h3>
<select id="pagamento">
<option value="">Escolha forma de pagamento</option>
<option>Pix</option>
<option>Cartão</option>
<option>Boleto</option>
</select>
<button class="buy" onclick="finalizarPedido()">Finalizar Pedido</button>
<div id="resumoPedido"></div>
</div>

<div>
<h2>📦 Histórico de Pedidos</h2>
<ul id="pedidos"></ul>

<h2>📊 Dashboard Administrativo</h2>
<p>Total faturado: <span id="totalFaturado">R$ 0</span></p>
<canvas id="graficoVendas" height="250"></canvas>
<canvas id="graficoMaisVendidos" height="250"></canvas>
</div>
</div>
</div>

<script>
//////////////////////
// SIMULA BACKEND
//////////////////////
let Servidor = {
livros:[
{titulo:"Dom Casmurro",autor:"Machado de Assis",categoria:"Romance",descricao:"Clássico da literatura brasileira.",preco:30,imagem:"https://upload.wikimedia.org/wikipedia/pt/7/7b/Dom_Casmurro.jpg"},
{titulo:"O Pequeno Príncipe",autor:"Antoine de Saint-Exupéry",categoria:"Fábula",descricao:"História poética sobre amizade e amor.",preco:25,imagem:"https://upload.wikimedia.org/wikipedia/pt/c/c3/O_Pequeno_Pr%C3%ADncipe.jpg"},
{titulo:"1984",autor:"George Orwell",categoria:"Ficção",descricao:"Romance distópico sobre controle e vigilância.",preco:40,imagem:"https://upload.wikimedia.org/wikipedia/pt/c/c3/1984first.jpg"},
{titulo:"Harry Potter",autor:"J.K. Rowling",categoria:"Fantasia",descricao:"A jornada de um jovem bruxo em Hogwarts.",preco:50,imagem:"https://upload.wikimedia.org/wikipedia/pt/5/5e/Harry_Potter_capa.jpg"}
],
pedidos: JSON.parse(localStorage.getItem("pedidos")) || [],
salvar(){localStorage.setItem("pedidos",JSON.stringify(this.pedidos));},
novoPedido(cliente,carrinho,pagamento){
    let total=0;
    carrinho.forEach(l=>total+=l.preco*l.quantidade);
    let pedido={cliente:{nome:cliente.nome,email:cliente.email,endereco:cliente.endereco},itens:carrinho.map(l=>({...l})),pagamento,total};
    this.pedidos.push(pedido);
    this.salvar();
    return pedido;
}
};

//////////////////////
// CLIENTE
//////////////////////
let cliente=null;
let carrinho=[];

function mensagem(txt,cor){let m=document.getElementById("msg");m.innerText=txt;m.style.color=cor;}
function emailValido(email){return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);}

function registrarCliente(){
    let nome=document.getElementById("clienteNome").value.trim();
    let email=document.getElementById("clienteEmail").value.trim();
    let endereco=document.getElementById("clienteEndereco").value.trim();
    let saldo=parseFloat(document.getElementById("clienteSaldo").value);
    if(nome==""||email==""||isNaN(saldo)){mensagem("Preencha todos os dados","red");return;}
    if(!emailValido(email)){mensagem("Email inválido","red");return;}
    cliente={nome,email,endereco,saldo};
    mensagem("Cliente registrado!","green");
    atualizarSaldo();
}

function atualizarSaldo(){document.getElementById("saldo").innerText=`💰 Saldo: R$ ${cliente.saldo.toFixed(2)}`;}

function adicionarCarrinho(index){
    let livro=Servidor.livros[index];
    let existente=carrinho.find(l=>l.titulo===livro.titulo);
    if(existente){existente.quantidade+=1;}else{carrinho.push({...livro,quantidade:1});}
    renderCarrinho();
}

function removerCarrinho(i){carrinho.splice(i,1);renderCarrinho();}

function finalizarPedido(){
    let pagamento=document.getElementById("pagamento").value;
    if(!cliente){alert("Registre o cliente primeiro");return;}
    if(carrinho.length==0){alert("Carrinho vazio");return;}
    if(pagamento==""){alert("Escolha forma de pagamento");return;}
    let total=carrinho.reduce((sum,l)=>sum+l.preco*l.quantidade,0);
    if(cliente.saldo<total){alert("Saldo insuficiente!");return;}
    cliente.saldo-=total;
    atualizarSaldo();
    let pedido=Servidor.novoPedido(cliente,carrinho,pagamento);
    mostrarResumo(pedido);
    carrinho=[];
    renderCarrinho();
    renderPedidos();
    atualizarDashboard();
    alert(`Pedido realizado! Total: R$ ${pedido.total.toFixed(2)}`);
}

//////////////////////
// INTERFACE
//////////////////////
function renderCatalogo(){
    let c=document.getElementById("catalogo");c.innerHTML="";
    Servidor.livros.forEach((l,i)=>{
        let div=document.createElement("div");div.className="book";
        div.innerHTML=`<img src="${l.imagem}" alt="${l.titulo}"><div>
        <b>${l.titulo}</b><br>Autor: ${l.autor}<br>Categoria: ${l.categoria}<br>${l.descricao}<br>Preço: R$ ${l.preco}<br>
        <button class="cart" onclick="adicionarCarrinho(${i})">Adicionar</button></div>`;
        c.appendChild(div);
    });
}

function renderCarrinho(){
    let c=document.getElementById("carrinho");c.innerHTML="";
    let total=0;
    carrinho.forEach((l,i)=>{
        total+=l.preco*l.quantidade;
        let div=document.createElement("div");
        div.innerHTML=`${l.titulo} - R$${l.preco} x ${l.quantidade} = R$${(l.preco*l.quantidade).toFixed(2)}
        <button class="remove" onclick="removerCarrinho(${i})">X</button>`;
        c.appendChild(div);
    });
    c.innerHTML+=`<b>Total do carrinho: R$ ${total.toFixed(2)}</b>`;
}

function mostrarResumo(pedido){
    let r=document.getElementById("resumoPedido");
    r.innerHTML=`<h3>🧾 Resumo do Pedido</h3>
    Cliente: ${pedido.cliente.nome}<br>Email: ${pedido.cliente.email}<br>Endereço: ${pedido.cliente.endereco}<br>Pagamento: ${pedido.pagamento}<br>Total pago: R$ ${pedido.total.toFixed(2)}
    <br>Itens:<ul>${pedido.itens.map(i=>`<li>${i.titulo} - R$${i.preco} x ${i.quantidade} = R$${(i.preco*i.quantidade).toFixed(2)}</li>`).join("")}</ul>`;
}

function renderPedidos(){
    let ul=document.getElementById("pedidos");ul.innerHTML="";
    Servidor.pedidos.forEach(p=>{
        let li=document.createElement("li");
        li.innerHTML=`Cliente: ${p.cliente.nome} | Pagamento: ${p.pagamento} | Total: R$ ${p.total.toFixed(2)} | Itens: ${p.itens.map(i=>i.titulo+" x"+i.quantidade).join(", ")}`;
        ul.appendChild(li);
    });
}

//////////////////////
// DASHBOARD
//////////////////////
function atualizarDashboard(){
    // Total faturado
    let totalFaturado = Servidor.pedidos.reduce((sum,p)=>sum+p.total,0);
    document.getElementById("totalFaturado").innerText = `R$ ${totalFaturado.toFixed(2)}`;

    // Vendas por categoria
    let categorias={};
    Servidor.pedidos.forEach(p=>{
        p.itens.forEach(i=>{
            categorias[i.categoria]=(categorias[i.categoria]||0)+i.quantidade;
        });
    });
    let ctxCat=document.getElementById("graficoVendas").getContext("2d");
    let labelsCat=Object.keys(categorias);
    let dataCat=Object.values(categorias);
    if(window.graficoCat) window.graficoCat.destroy();
    window.graficoCat=new Chart(ctxCat,{
        type:'bar',
        data:{labels:labelsCat,datasets:[{label:'Vendas por Categoria',data:dataCat,backgroundColor:'#007bff'}]},
        options:{responsive:true,plugins:{legend:{display:false}}}
    });

    // Livros mais vendidos
    let livrosVendidos={};
    Servidor.pedidos.forEach(p=>{
        p.itens.forEach(i=>{
            livrosVendidos[i.titulo]=(livrosVendidos[i.titulo]||0)+i.quantidade;
        });
    });
    let ctxLiv=document.getElementById("graficoMaisVendidos").getContext("2d");
    let labelsLiv=Object.keys(livrosVendidos);
    let dataLiv=Object.values(livrosVendidos);
    if(window.graficoLiv) window.graficoLiv.destroy();
    window.graficoLiv=new Chart(ctxLiv,{
        type:'pie',
        data:{labels:labelsLiv,datasets:[{label:'Livros mais vendidos',data:dataLiv,backgroundColor:['#ff6384','#36a2eb','#ffcd56','#4bc0c0']}]},
        options:{responsive:true}
    });
}

renderCatalogo();
renderCarrinho();
renderPedidos();
atualizarDashboard();
</script>
</body>
</html>
