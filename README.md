# Pechup
Site officiel Pechu<!doctype html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="description" content="Pech'Up — des idées pour mieux communiquer et trouver les bons mots.">
<title>Pech'Up — Trouve les bons mots</title>
<style>
:root{--bg:#0c0912;--panel:#171120;--panel2:#21172d;--pink:#f05bbd;--purple:#9b6cff;--text:#f8f3fc;--muted:#b9adc5;--line:#382a46}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:radial-gradient(ellipse at 80% 0%,#302044 0,transparent 38%),var(--bg);color:var(--text);font:16px/1.55 Arial,Helvetica,sans-serif}a{color:inherit;text-decoration:none}.wrap{width:min(1100px,92%);margin:auto}
header{position:sticky;top:0;z-index:20;background:#0c0912ed;backdrop-filter:blur(12px);border-bottom:1px solid #ffffff18}.nav{min-height:70px;display:flex;align-items:center;justify-content:space-between;gap:14px}.logo{font-size:25px;font-weight:800;letter-spacing:-1px}.logo span{color:var(--pink)}nav{display:flex;align-items:center;gap:20px;color:var(--muted);font-size:14px}nav a:hover{color:white}
.btn{display:inline-flex;align-items:center;justify-content:center;border:0;border-radius:12px;padding:12px 18px;background:linear-gradient(110deg,var(--purple),var(--pink));color:white;font-weight:700;cursor:pointer}.btn:disabled{opacity:.55;cursor:wait}.btn.secondary{background:#2b2038;border:1px solid var(--line)}.btn.google{background:white;color:#222;border:1px solid #ddd}
.menu-toggle{display:none;background:#2b2038;color:white;border:1px solid var(--line);border-radius:10px;padding:10px 13px;font-size:18px}
.hero{padding:60px 0 45px;display:grid;grid-template-columns:1.1fr .9fr;gap:35px;align-items:center}.eyebrow{color:#e9a0e1;font-weight:700;font-size:13px;letter-spacing:2px;text-transform:uppercase}h1{font-size:clamp(38px,6vw,64px);line-height:1.04;margin:14px 0}h1 span{background:linear-gradient(90deg,#bd91ff,#ff85cc);background-clip:text;-webkit-background-clip:text;color:transparent}.hero p,.muted{color:var(--muted)}.hero p{font-size:17px}.actions{display:flex;gap:12px;flex-wrap:wrap;margin-top:25px}
.preview,.card,.account{background:var(--panel);border:1px solid var(--line);border-radius:18px;padding:22px}.preview{background:linear-gradient(145deg,#251832,#130f1b);border-color:#4b365d;box-shadow:0 20px 70px #0008}.preview-top{display:flex;justify-content:space-between;color:var(--muted);font-size:13px;margin-bottom:18px}.bubble{padding:13px 15px;border-radius:15px;margin:12px 0;max-width:85%;font-size:14px}.left{background:#30243c}.right{background:#713f82;margin-left:auto}.suggest{border:1px solid #68457c;background:#261a31;border-radius:15px;padding:15px;margin-top:18px}.suggest small{color:#e8a1e5}
section{padding:42px 0;scroll-margin-top:85px}.section-head{text-align:center;margin:0 auto 28px;max-width:650px}.section-head h2{font-size:32px;margin:0 0 8px}.section-head p{color:var(--muted)}.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}.card h3{margin:10px 0 5px}.card p{color:var(--muted);font-size:14px}.tool{display:grid;grid-template-columns:1fr 1fr;gap:20px}.field{width:100%;padding:13px;border-radius:11px;border:1px solid var(--line);background:#100c17;color:white;margin:8px 0 14px}.upload{border:1px dashed #76568e;border-radius:15px;padding:22px;text-align:center;background:#171020}.result{min-height:110px;background:#100c17;border:1px solid var(--line);border-radius:13px;padding:15px;color:var(--muted);white-space:pre-wrap}.tag{display:inline-block;background:#352341;color:#e9b4e8;border-radius:20px;padding:5px 10px;font-size:12px;margin:3px}.vip{background:linear-gradient(120deg,#281b3b,#321d38);border:1px solid #68446e;border-radius:22px;padding:30px;text-align:center}.price{font-size:34px;font-weight:800;margin:8px}.account{display:none;margin:25px auto}.authgrid,.plan-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:14px}.plan{background:var(--panel2);border:1px solid var(--line);padding:15px;border-radius:14px}.notice{padding:14px;background:#21172d;border-radius:10px;margin:12px 0;color:var(--muted)}.status{color:#e9a0e1;font-size:14px;overflow-wrap:anywhere}.hidden{display:none!important}.auth-divider{text-align:center;color:var(--muted);margin:12px 0}.lesson{cursor:pointer;text-align:left;color:inherit;width:100%;font:inherit}.lesson:hover{border-color:#9b6cff}.modal{position:fixed;inset:0;background:#000b;z-index:50;display:none;align-items:center;justify-content:center;padding:18px}.modal.open{display:flex}.modal-box{width:min(620px,100%);max-height:85vh;overflow:auto;background:var(--panel);border:1px solid #68446e;border-radius:18px;padding:24px}.modal-head{display:flex;justify-content:space-between;gap:12px;align-items:center}.close{background:#30243c;color:white;border:1px solid var(--line);border-radius:9px;padding:8px 12px;cursor:pointer}footer{border-top:1px solid #ffffff18;padding:25px 0;color:var(--muted);font-size:13px}
@media(max-width:760px){.nav{flex-wrap:wrap;padding:10px 0}.menu-toggle{display:inline-flex}nav{display:none;order:3;width:100%;flex-direction:column;align-items:stretch;gap:0;padding:8px 0 12px}nav.open{display:flex}nav a{padding:11px 5px;border-top:1px solid #ffffff12}.hero,.tool,.authgrid{grid-template-columns:1fr}.grid,.plan-grid{grid-template-columns:1fr}.hero{padding-top:38px}.hero h1{font-size:43px}.account{padding:16px}}
</style>
</head>
<body>
<header><div class="wrap nav">
<a class="logo" href="#accueil">pech<span>'</span>up</a>
<nav id="mainNav"><a href="#outil">Analyse</a><a href="#generateur">Générateur</a><a href="#academie">Académie</a><a href="#vip">VIP</a></nav>
<div style="display:flex;gap:8px;align-items:center"><button class="menu-toggle" id="menuToggle" aria-label="Ouvrir le menu" aria-expanded="false">☰</button><button class="btn" id="accountButton">Connexion</button></div>
</div></header>
<main id="accueil">
<div class="wrap hero"><div><div class="eyebrow">L'art de trouver les bons mots</div><h1>La bonne réponse,<br><span>au bon moment.</span></h1><p>Une conversation te bloque ? Pech'Up t'aide à trouver des réponses naturelles, drôles, romantiques ou audacieuses, sans perdre ta personnalité.</p><div class="actions"><a class="btn" href="#outil">Analyser une conversation</a><a class="btn secondary" href="#academie">Découvrir l'Académie</a></div><p><small>Réservé aux personnes de 18 ans et plus.</small></p></div>
<div class="preview"><div class="preview-top"><b>Exemple de conversation</b><span>APERÇU</span></div><div class="bubble left">Elle : « Tu fais quoi de beau ? »</div><div class="bubble right">Moi : « Je cherchais justement une bonne raison de sourire. »</div><div class="bubble left">Elle : « Ah oui ? Laquelle ? »</div><div class="suggest"><small>✦ IDÉE DE RÉPONSE</small><br><b>« Je crois que je viens de la trouver… mais je te laisse deviner. »</b></div></div></div>
<div class="wrap"><div class="account" id="accountPanel">
<h2>Mon compte Pech'Up</h2><p id="authStatus">Connecte-toi ou crée ton compte.</p>
<div id="authForms"><button class="btn google" id="googleButton" style="width:100%;margin:10px 0">Continuer avec Google</button><div class="auth-divider">OU UTILISER SON E-MAIL</div>
<div class="authgrid"><div><h3>Créer un compte</h3><input class="field" id="signupEmail" type="email" autocomplete="email" placeholder="Adresse e-mail"><input class="field" id="signupPassword" type="password" autocomplete="new-password" placeholder="Mot de passe (6 caractères minimum)"><button class="btn" id="signupButton">Créer mon compte</button></div>
<div><h3>Se connecter</h3><input class="field" id="loginEmail" type="email" autocomplete="email" placeholder="Adresse e-mail"><input class="field" id="loginPassword" type="password" autocomplete="current-password" placeholder="Mot de passe"><button class="btn" id="loginButton">Me connecter</button></div></div></div>
<div id="loggedArea" class="hidden"><p>Connecté avec : <b id="userEmail"></b></p><h3>Mon abonnement</h3><div id="subscriptionList" class="notice">Chargement...</div><h3>Choisir une formule</h3><div id="planList" class="plan-grid"></div>
<div id="paymentForm" class="hidden"><h3>Paiement MTN Mobile Money</h3><div class="notice"><b>Montant : <span id="paymentAmount"></span> FCFA</b><br>Code marchand : <b id="merchantCode">471870</b><br><br>1. Compose *105#.<br>2. Choisis « Payer avec MoMo ».<br>3. Entre le code marchand et le montant indiqué.<br>4. Confirme avec ton propre code PIN.<br>5. Reviens ici pour envoyer ton reçu. Ne communique jamais ton PIN.</div><label for="transactionRef">Référence de transaction</label><input class="field" id="transactionRef" maxlength="100" placeholder="Référence du paiement"><label for="proofFile">Capture du reçu (image, 5 Mo maximum)</label><input class="field" id="proofFile" type="file" accept="image/jpeg,image/png,image/webp"><button class="btn" id="paymentButton">Envoyer mon justificatif</button></div><p><button class="btn secondary" id="logoutButton">Me déconnecter</button></p></div>
<p id="accountMessage" class="status" role="status" aria-live="polite"></p></div></div>
<section id="outil"><div class="wrap"><div class="section-head"><h2>Analyse ta conversation</h2><p>Ajoute une capture d'écran et choisis le ton souhaité.</p></div><div class="tool"><div class="card"><h3>① Ta capture d'écran</h3><div class="upload"><label for="image">Choisir une image</label><input class="field" id="image" type="file" accept="image/jpeg,image/png,image/webp"><img id="previewImg" alt="Aperçu de la capture" class="hidden" style="max-width:100%;border-radius:10px"></div><label for="tone">Style de réponse</label><select class="field" id="tone"><option>Naturel</option><option>Romantique</option><option>Drôle</option><option>Séducteur</option><option>Mystérieux</option><option>Direct</option></select><button class="btn" id="analyzeButton">Obtenir une idée de réponse</button></div><div class="card"><h3>② Ta suggestion</h3><div class="result" id="result">La suggestion apparaîtra ici.</div><p class="muted"><small>Mode démonstration : l'IA n'est pas encore connectée et ne lit pas réellement l'image.</small></p></div></div></div></section>
<section id="generateur"><div class="wrap"><div class="section-head"><h2>Générateur de messages</h2><p>Décris la situation et prépare un message adapté.</p></div><div class="card"><label for="situation">Décris la situation</label><textarea id="situation" class="field" rows="3" maxlength="1200" placeholder="Ex. : Je veux relancer une conversation..."></textarea><label for="genTone">Ton souhaité</label><select id="genTone" class="field"><option>Naturel</option><option>Romantique</option><option>Drôle</option><option>Séducteur</option><option>Mystérieux</option><option>Direct</option></select><button class="btn" id="generateButton">Générer une idée</button><div class="result" id="genResult" style="margin-top:14px">Ton idée apparaîtra ici.</div><small class="muted">Mode démonstration : le générateur IA sera connecté ultérieurement.</small></div></div></section>
<section id="academie"><div class="wrap"><div class="section-head"><h2>L'Académie Pech'Up</h2><p>Développe ton aisance et apprends à mieux communiquer.</p></div><div class="grid">
<button class="card lesson" data-lesson="start"><div class="ico">💬</div><h3>Bien commencer</h3><p>Aborder quelqu'un avec naturel et lancer une conversation sans pression.</p><span class="tag">Lire la leçon →</span></button>
<button class="card lesson" data-lesson="exchange"><div class="ico">🧠</div><h3>Comprendre les échanges</h3><p>Repérer le ton d'une discussion et savoir quand poursuivre ou prendre du recul.</p><span class="tag">Lire la leçon →</span></button>
<button class="card lesson" data-lesson="confidence"><div class="ico">✨</div><h3>Confiance et authenticité</h3><p>Exprimer son intérêt avec respect, assurance et sincérité.</p><span class="tag">Lire la leçon →</span></button>
</div></div></section>
<section id="vip"><div class="wrap"><div class="vip"><div class="eyebrow">Espace premium</div><h2>Débloque toute l'expérience Pech'Up</h2><p class="muted">Plus d'analyses, des suggestions avancées et l'accès aux contenus premium.</p><div class="price">VIP</div><p>À partir de 1 000 FCFA</p><span class="tag">MTN Mobile Money</span><p><button class="btn" id="vipButton">Choisir mon abonnement</button></p><small class="muted">Activation après vérification manuelle du paiement.</small></div></div></section>
</main>
<footer><div class="wrap">© Pech'Up — Service destiné aux personnes de 18 ans et plus. Respect, consentement et confidentialité avant tout.</div></footer>
<div class="modal" id="lessonModal" role="dialog" aria-modal="true" aria-labelledby="lessonTitle"><div class="modal-box"><div class="modal-head"><h2 id="lessonTitle"></h2><button class="close" id="closeLesson" aria-label="Fermer">Fermer ✕</button></div><div id="lessonBody"></div></div></div>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script>
(() => {
'use strict';
const SUPABASE_URL='https://mbcspolddoozbzctsbpj.supabase.co';
const SUPABASE_KEY='sb_publishable_98tNF7DAgh2J_VoZoZLwMg_FmZBP7Sz';
const SITE_URL='https://okanapangou209-byte.github.io/Pechup/';
const $=id=>document.getElementById(id);
let supabase=null, currentUser=null, selectedPlan=null, accountLoadedFor=null;
const setMessage=t=>{$('accountMessage').textContent=t||''};
function showAccount(){const p=$('accountPanel');p.style.display='block';p.scrollIntoView({behavior:'smooth',block:'start'});}
function setBusy(button,on,label){if(!button)return;button.disabled=on;if(on){button.dataset.oldText=button.textContent;button.textContent=label||'Patiente…';}else{button.textContent=button.dataset.oldText||button.textContent;}}
function updateHeader(user){$('accountButton').textContent=user?(user.user_metadata?.full_name||user.email||'Mon compte'):'Connexion';}
function resetAccount(){selectedPlan=null;$('paymentForm').classList.add('hidden');currentUser=null;accountLoadedFor=null;$('authForms').classList.remove('hidden');$('loggedArea').classList.add('hidden');$('authStatus').textContent='Connecte-toi ou crée ton compte.';updateHeader(null);}
async function loadPlans(){const target=$('planList');target.textContent='Chargement des formules…';const {data,error}=await supabase.from('plans').select('id,code,name,duration_days,price_xaf').eq('active',true).order('price_xaf');if(error){target.textContent='Impossible de charger les formules. Réessaie plus tard.';setMessage('Erreur de chargement des formules : '+error.message);return;}target.replaceChildren();if(!data?.length){target.textContent='Aucune formule disponible pour le moment.';return;}data.forEach(plan=>{const card=document.createElement('div');card.className='plan';const h=document.createElement('h3');h.textContent=(plan.name||plan.code||'Abonnement')+' — '+plan.duration_days+' jours';const p=document.createElement('p');p.textContent=Number(plan.price_xaf).toLocaleString('fr-FR')+' FCFA';const b=document.createElement('button');b.className='btn';b.textContent='Choisir cette formule';b.addEventListener('click',()=>choosePlan(plan));card.append(h,p,b);target.append(card);});}
async function loadSubscriptions(user){
 const target=$('subscriptionList'); target.textContent='Chargement…';
 const {data,error}=await supabase.from('subscriptions').select('status,starts_at,ends_at,plan_id').eq('user_id',user.id).order('created_at',{ascending:false});
 if(error){target.textContent='Impossible de charger les abonnements.';return;}
 if(!data||!data.length){target.textContent='Tu n’as pas encore d’abonnement activé.';return;}
 target.replaceChildren(); data.forEach(item=>{const p=document.createElement('p');p.textContent='Statut : '+(item.status||'En attente')+(item.ends_at?' — Fin : '+new Date(item.ends_at).toLocaleDateString('fr-FR'):'');target.append(p);});
}
async function choosePlan(plan){
 if(!currentUser){showAccount();setMessage('Connecte-toi pour choisir un abonnement.');return;}
 selectedPlan=plan; $('paymentAmount').textContent=Number(plan.price_xaf).toLocaleString('fr-FR'); $('paymentForm').classList.remove('hidden'); $('paymentForm').scrollIntoView({behavior:'smooth',block:'center'});
}
async function sendProof(){
 if(!currentUser||!selectedPlan){setMessage('Connecte-toi et choisis une formule.');return;}
 const ref=$('transactionRef').value.trim(), file=$('proofFile').files[0];
 if(!ref||!file){setMessage('Ajoute la référence et la capture du reçu.');return;}
 if(!['image/jpeg','image/png','image/webp'].includes(file.type)||file.size>5*1024*1024){setMessage('Image non valide : JPG, PNG ou WEBP, 5 Mo maximum.');return;}
 const btn=$('paymentButton');setBusy(btn,true,'Envoi…');
 try{
  const path=currentUser.id+'/'+Date.now()+'-'+file.name.replace(/[^a-zA-Z0-9._-]/g,'_');
  const {error:upErr}=await supabase.storage.from('payment-proofs').upload(path,file,{contentType:file.type,upsert:false});
  if(upErr)throw upErr;
  const {error:dbErr}=await supabase.from('payment_requests').insert({user_id:currentUser.id,plan_id:selectedPlan.id,amount_xaf:selectedPlan.price_xaf,transaction_reference:ref,proof_path:path});
  if(dbErr)throw dbErr;
  setMessage('Justificatif envoyé. Ton abonnement sera activé après vérification du paiement.');$('transactionRef').value='';$('proofFile').value='';
 }catch(e){setMessage('Échec de l’envoi : '+(e.message||'erreur inconnue')+'. Vérifie ta connexion et réessaie.');}
 finally{setBusy(btn,false);}
}
async function refreshUser(user){
 currentUser=user; updateHeader(user); $('authForms').classList.add('hidden'); $('loggedArea').classList.remove('hidden'); $('userEmail').textContent=user.email||user.user_metadata?.full_name||'Compte connecté'; $('authStatus').textContent='Connexion réussie.';
 if(accountLoadedFor!==user.id){accountLoadedFor=user.id;await Promise.all([loadPlans(),loadSubscriptions(user)]);}
}
function openLesson(key){
 const lessons={
  start:['Bien commencer','Une bonne conversation commence simplement. Observe le contexte, rebondis sur un détail réel et pose une question ouverte. Évite les phrases copiées-collées et laisse à l’autre personne la liberté de répondre.'],
  exchange:['Comprendre les échanges','Regarde le ton, la régularité et la réciprocité. Une réponse courte ne signifie pas toujours un désintérêt : considère l’ensemble de l’échange. Si la personne ne relance jamais, prends du recul sans insister.'],
  confidence:['Confiance et authenticité','Exprime ton intérêt clairement, sans jouer un rôle. Reste respectueux, accepte les limites et ne confonds pas assurance et pression. Une conversation saine repose sur le consentement et la réciprocité.']
 };
 const lesson=lessons[key];if(!lesson)return;$('lessonTitle').textContent=lesson[0];$('lessonBody').textContent=lesson[1];$('lessonModal').classList.add('open');
}
function init(){
 $('accountButton').addEventListener('click',showAccount);
 $('menuToggle').addEventListener('click',()=>{const o=$('mainNav').classList.toggle('open');$('menuToggle').setAttribute('aria-expanded',String(o));});
 document.querySelectorAll('#mainNav a').forEach(a=>a.addEventListener('click',()=>$('mainNav').classList.remove('open')));
 $('vipButton').addEventListener('click',()=>{showAccount();if(currentUser){$('planList').scrollIntoView({behavior:'smooth',block:'center'});}else setMessage('Connecte-toi pour choisir ton abonnement VIP.');});
 document.querySelectorAll('[data-lesson]').forEach(b=>b.addEventListener('click',()=>openLesson(b.dataset.lesson)));
 $('closeLesson').addEventListener('click',()=>$('lessonModal').classList.remove('open'));
 $('lessonModal').addEventListener('click',e=>{if(e.target===$('lessonModal'))$('lessonModal').classList.remove('open');});
 $('googleButton').addEventListener('click',async()=>{try{if(!supabase)throw new Error('Service de connexion indisponible. Recharge la page.');const {error}=await supabase.auth.signInWithOAuth({provider:'google',options:{redirectTo:SITE_URL}});if(errorp.
