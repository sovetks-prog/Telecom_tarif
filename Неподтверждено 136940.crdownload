var CATS={ftth:'Оптика FTTH',wireless:'Беспроводной интернет',mobile:'Мобильная связь'};
function $(s){return document.querySelector(s)}
function esc(v){return String(v==null?'':v).replace(/[&<>"']/g,function(c){return{'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]})}
function fmt(n){return Number(n).toLocaleString('ru-RU')+' ₸'}
function wa(S,text){return 'https://wa.me/'+String(S.wa).replace(/\D/g,'')+'?text='+encodeURIComponent(text)}
function tar(S,id){return S.tariffs.filter(function(t){return t.id===id})[0]}
function modal(h){var m=$('#modal');m.innerHTML=h?'<div class="box">'+h+'</div>':'';m.className=h?'on':''}
function card(t){
 var f=t.feats.split('\n').filter(Boolean).map(function(x){return '<li>'+esc(x)+'</li>'}).join('');
 return '<div class="c">'+(t.hot?'<span class="hot">Хит</span>':'')+'<h3>'+esc(t.name)+'</h3><div class="mn">'+esc(t.main)+'</div><div class="pr">'+fmt(t.price)+' <small>/ мес</small></div><ul>'+f+'</ul><div class="sp"></div><button onclick="openOrder(\''+t.id+'\')">Подключить</button></div>'}
function orderForm(S,id,manual){
 var o=S.tariffs.map(function(t){return '<option value="'+t.id+'"'+(t.id===id?' selected':'')+'>'+esc(t.name)+' — '+fmt(t.price)+'</option>'}).join('');
 return '<h3>'+(manual?'Новая заявка':'Заявка на подключение')+'</h3><label>Тариф</label><select id="ot">'+o+'</select><label>Имя</label><input id="on" autocomplete="name"><label>Телефон</label><input id="op" type="tel" placeholder="+7 7__ ___ __ __" autocomplete="tel"><label>Город, адрес подключения</label><input id="oa"><label>Комментарий</label><textarea id="oc" rows="2"></textarea><div class="row"><button onclick="sendOrder('+(manual?1:0)+')">'+(manual?'Сохранить':'Отправить заявку')+'</button><button class="g2" onclick="modal()">Отмена</button></div>'}
function readOrder(S){
 var t=tar(S,$('#ot').value),nm=$('#on').value.trim(),ph=$('#op').value.trim();
 if(!nm||ph.replace(/\D/g,'').length<10){$('#on').style.borderColor=nm?'':'var(--bad)';$('#op').style.borderColor=ph.replace(/\D/g,'').length<10?'var(--bad)':'';return null}
 return{id:'o'+Date.now().toString(36),tariffId:t.id,tariffName:t.name,price:t.price,name:nm,phone:ph,address:$('#oa').value.trim(),comment:$('#oc').value.trim(),status:'new',created:Date.now()}}
