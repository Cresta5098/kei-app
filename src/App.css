import { useState, useEffect, useRef, useCallback, createContext, useContext } from "react";

// ════════════════════════════════════════════════════════
// CONTEXTO GLOBAL DE ACESSIBILIDADE E PROGRESSO
// ════════════════════════════════════════════════════════
const AppCtx = createContext(null);
function useApp() { return useContext(AppCtx); }

// ════════════════════════════════════════════════════════
// PALETA DE CORES (normal + modo calmo)
// ════════════════════════════════════════════════════════
const PALETA_NORMAL = {
  bg:"#F7F4FF", card:"#FFFFFF", primary:"#6C4FD4", primaryLight:"#EDE8FF",
  success:"#2ECC71", successLight:"#D5F5E3", danger:"#E74C3C", dangerLight:"#FDEDEC",
  warning:"#F39C12", warningLight:"#FEF9E7", text:"#1A1A2E", soft:"#6B7280", border:"#E5E0F8",
  orange:"#E67E22", orangeLight:"#FEF0E0", blue:"#3498DB", blueLight:"#EBF5FB",
  green:"#27AE60", greenLight:"#EAFAF1", red:"#C0392B", redLight:"#FDEDEC",
  pink:"#E91E8C", pinkLight:"#FCE4F3", teal:"#16A085", tealLight:"#E8F8F5",
  navBg:"#FFFFFF", navBorder:"#E5E0F8", shadow:true,
};
const PALETA_CALMA = {
  bg:"#F5F4F0", card:"#FAFAF8", primary:"#4A6FA5", primaryLight:"#E8EEF7",
  success:"#4A8C5C", successLight:"#E8F3EC", danger:"#8C4A4A", dangerLight:"#F3E8E8",
  warning:"#8C7A4A", warningLight:"#F3EFE8", text:"#2C2C2C", soft:"#6B6B6B", border:"#DDDBD5",
  orange:"#8C6A4A", orangeLight:"#F3EDE8", blue:"#4A6FA5", blueLight:"#E8EEF7",
  green:"#4A8C5C", greenLight:"#E8F3EC", red:"#8C4A4A", redLight:"#F3E8E8",
  pink:"#8C4A7A", pinkLight:"#F3E8EF", teal:"#4A7A8C", tealLight:"#E8EFF3",
  navBg:"#EEECEA", navBorder:"#DDDBD5", shadow:false,
};

// ════════════════════════════════════════════════════════
// DADOS
// ════════════════════════════════════════════════════════
const LETRAS = [
  {char:"A",emoji:"🍎",palavra:"Abacaxi",libras:"A",imagem:"https://upload.wikimedia.org/wikipedia/commons/thumb/1/15/Red_Apple.jpg/320px-Red_Apple.jpg"},
  {char:"B",emoji:"🎈",palavra:"Bola",libras:"B",imagem:"https://upload.wikimedia.org/wikipedia/commons/thumb/2/2e/Bola_de_futebol.jpg/320px-Bola_de_futebol.jpg"},
  {char:"C",emoji:"🏠",palavra:"Casa",libras:"C",imagem:"https://upload.wikimedia.org/wikipedia/commons/thumb/a/a5/Tsunami_by_hokusai_19th_century.jpg/320px-Tsunami_by_hokusai_19th_century.jpg"},
  {char:"D",emoji:"🌟",palavra:"Dente",libras:"D",imagem:null},
  {char:"E",emoji:"⭐",palavra:"Estrela",libras:"E",imagem:null},
  {char:"F",emoji:"🌸",palavra:"Flor",libras:"F",imagem:null},
  {char:"G",emoji:"🐱",palavra:"Gato",libras:"G",imagem:null},
  {char:"H",emoji:"🧑",palavra:"Homem",libras:"H",imagem:null},
  {char:"I",emoji:"🏝️",palavra:"Ilha",libras:"I",imagem:null},
  {char:"J",emoji:"🌴",palavra:"Janela",libras:"J",imagem:null},
  {char:"K",emoji:"🥝",palavra:"Kiwi",libras:"K",imagem:null},
  {char:"L",emoji:"🌙",palavra:"Lua",libras:"L",imagem:null},
  {char:"M",emoji:"🍎",palavra:"Maçã",libras:"M",imagem:null},
  {char:"N",emoji:"☁️",palavra:"Nuvem",libras:"N",imagem:null},
  {char:"O",emoji:"🐑",palavra:"Ovelha",libras:"O",imagem:null},
  {char:"P",emoji:"🐟",palavra:"Peixe",libras:"P",imagem:null},
  {char:"Q",emoji:"🧀",palavra:"Queijo",libras:"Q",imagem:null},
  {char:"R",emoji:"🌹",palavra:"Rosa",libras:"R",imagem:null},
  {char:"S",emoji:"☀️",palavra:"Sol",libras:"S",imagem:null},
  {char:"T",emoji:"🐢",palavra:"Tartaruga",libras:"T",imagem:null},
  {char:"U",emoji:"🍇",palavra:"Uva",libras:"U",imagem:null},
  {char:"V",emoji:"🌬️",palavra:"Vento",libras:"V",imagem:null},
  {char:"X",emoji:"🎸",palavra:"Xilofone",libras:"X",imagem:null},
  {char:"Z",emoji:"🦓",palavra:"Zebra",libras:"Z",imagem:null},
];
const NUMEROS = [
  {num:0,nome:"Zero",objetos:[]},
  {num:1,nome:"Um",objetos:["⭐"]},
  {num:2,nome:"Dois",objetos:["🐦","🐦"]},
  {num:3,nome:"Três",objetos:["🍎","🍎","🍎"]},
  {num:4,nome:"Quatro",objetos:["🌸","🌸","🌸","🌸"]},
  {num:5,nome:"Cinco",objetos:["🐟","🐟","🐟","🐟","🐟"]},
  {num:6,nome:"Seis",objetos:["🎈","🎈","🎈","🎈","🎈","🎈"]},
  {num:7,nome:"Sete",objetos:["🌟","🌟","🌟","🌟","🌟","🌟","🌟"]},
  {num:8,nome:"Oito",objetos:["🍪","🍪","🍪","🍪","🍪","🍪","🍪","🍪"]},
  {num:9,nome:"Nove",objetos:["🦋","🦋","🦋","🦋","🦋","🦋","🦋","🦋","🦋"]},
  {num:10,nome:"Dez",objetos:["🎯","🎯","🎯","🎯","🎯","🎯","🎯","🎯","🎯","🎯"]},
];
const CORES = [
  {nome:"Vermelho",hex:"#E74C3C",emoji:"❤️",exemplo:"Maçã"},
  {nome:"Azul",hex:"#3498DB",emoji:"💙",exemplo:"Céu"},
  {nome:"Amarelo",hex:"#F1C40F",emoji:"💛",exemplo:"Sol"},
  {nome:"Verde",hex:"#2ECC71",emoji:"💚",exemplo:"Grama"},
  {nome:"Laranja",hex:"#E67E22",emoji:"🧡",exemplo:"Laranja"},
  {nome:"Rosa",hex:"#FF69B4",emoji:"🩷",exemplo:"Flor"},
  {nome:"Roxo",hex:"#9B59B6",emoji:"💜",exemplo:"Uva"},
  {nome:"Branco",hex:"#ECF0F1",emoji:"🤍",exemplo:"Nuvem",dark:true},
  {nome:"Preto",hex:"#2C3E50",emoji:"🖤",exemplo:"Noite"},
  {nome:"Marrom",hex:"#A0522D",emoji:"🤎",exemplo:"Chocolate"},
];
const MATERIAS = {
  portugues:{nome:"Português",emoji:"📖",topicos:[
    {titulo:"Vogais e Consoantes",emoji:"🔤",facil:[
      {tipo:"texto",texto:"As VOGAIS são: A, E, I, O, U."},
      {tipo:"destaque",itens:["A","E","I","O","U"]},
      {tipo:"dica",texto:"As vogais são os sons mais abertos!"},
    ],medio:[
      {tipo:"texto",texto:"As VOGAIS são: A, E, I, O, U. São os sons mais abertos da fala."},
      {tipo:"destaque",itens:["🅰️ A - aberto","🅴 E - fechado","🅸 I - agudo","🅾️ O - redondo","🆄 U - profundo"]},
      {tipo:"texto",texto:"As CONSOANTES são todas as outras letras do alfabeto."},
      {tipo:"dica",texto:"Toda sílaba tem pelo menos uma vogal!"},
    ],avancado:[
      {tipo:"texto",texto:"As VOGAIS (A,E,I,O,U) são fonemas produzidos com a passagem livre do ar pela boca. As CONSOANTES dependem de alguma obstrução parcial ou total do fluxo de ar."},
      {tipo:"destaque",itens:["Vogais abertas: A, É, Ó","Vogais fechadas: Ê, Ô","Vogais altas: I, U","Semi-vogais: em ditongos como 'pai', 'meu'"]},
      {tipo:"dica",texto:"Em português, toda sílaba obrigatoriamente contém um núcleo vocálico!"},
    ]},
    {titulo:"Sílabas",emoji:"🔡",facil:[
      {tipo:"texto",texto:"Sílaba é cada parte de uma palavra."},
      {tipo:"destaque",itens:["CA-SA","SO-L","LU-A"]},
      {tipo:"dica",texto:"Bata palmas para contar as sílabas!"},
    ],medio:[
      {tipo:"texto",texto:"Sílaba é cada parte de uma palavra quando a separamos ao pronunciar."},
      {tipo:"destaque",itens:["CA-SA → 2 sílabas","JA-NE-LA → 3 sílabas","A-BA-CA-XI → 4 sílabas","SOL → 1 sílaba"]},
      {tipo:"dica",texto:"Bata palmas enquanto fala a palavra. Cada palma é uma sílaba!"},
    ],avancado:[
      {tipo:"texto",texto:"As palavras são classificadas pelo número de sílabas: monossílabas (1), dissílabas (2), trissílabas (3) e polissílabas (4 ou mais)."},
      {tipo:"destaque",itens:["Monossílaba: sol, mar, pé","Dissílaba: ca-sa, li-vro","Trissílaba: á-vo-re","Polissílaba: a-ba-ca-te"]},
      {tipo:"dica",texto:"A sílaba tônica é a pronunciada com mais força. Ela determina a acentuação!"},
    ]},
  ]},
  matematica:{nome:"Matemática",emoji:"🔢",topicos:[
    {titulo:"Adição",emoji:"➕",facil:[
      {tipo:"texto",texto:"Adição é juntar números."},
      {tipo:"destaque",itens:["1 + 1 = 2","2 + 2 = 4","3 + 1 = 4"]},
      {tipo:"dica",texto:"Use os dedos para contar!"},
    ],medio:[
      {tipo:"texto",texto:"Adição é juntar duas ou mais quantidades. Usamos o sinal de + (mais)."},
      {tipo:"destaque",itens:["2 + 3 = 5","🍎🍎 + 🍎🍎🍎 = 🍎🍎🍎🍎🍎","10 + 5 = 15","100 + 200 = 300"]},
      {tipo:"dica",texto:"Comece pelo maior número e conte os outros nos dedos!"},
    ],avancado:[
      {tipo:"texto",texto:"Na adição, a ordem dos números não altera o resultado (propriedade comutativa): a + b = b + a."},
      {tipo:"destaque",itens:["Comutativa: 3+5 = 5+3 = 8","Associativa: (2+3)+4 = 2+(3+4)","Elemento neutro: qualquer número + 0 = ele mesmo"]},
      {tipo:"dica",texto:"Em cálculo mental, agrupe números que somam 10 primeiro!"},
    ]},
    {titulo:"Subtração",emoji:"➖",facil:[
      {tipo:"texto",texto:"Subtração é tirar uma quantidade."},
      {tipo:"destaque",itens:["3 - 1 = 2","4 - 2 = 2","5 - 5 = 0"]},
      {tipo:"dica",texto:"Pense em balas que você come!"},
    ],medio:[
      {tipo:"texto",texto:"Subtração é tirar uma quantidade de outra. Usamos o sinal de - (menos)."},
      {tipo:"destaque",itens:["5 - 2 = 3","10 - 4 = 6","20 - 7 = 13"]},
      {tipo:"dica",texto:"Se você tem 8 balas e come 3, ficam 5 balas."},
    ],avancado:[
      {tipo:"texto",texto:"A subtração é a operação inversa da adição. Se a + b = c, então c - b = a e c - a = b."},
      {tipo:"destaque",itens:["Minuendo - Subtraendo = Diferença","Prova real: 15-7=8 → 8+7=15","Subtração não é comutativa: 5-3 ≠ 3-5"]},
      {tipo:"dica",texto:"Para subtrair mentalmente, transforme em adição: 53-28 → 28+?=53"},
    ]},
  ]},
  ciencias:{nome:"Ciências",emoji:"🔬",topicos:[
    {titulo:"O Corpo Humano",emoji:"🧍",facil:[
      {tipo:"texto",texto:"Nosso corpo tem muitas partes."},
      {tipo:"destaque",itens:["🧠 Cabeça — pensa","❤️ Peito — coração","🦵 Pernas — andam","👁️ Olhos — veem"]},
      {tipo:"dica",texto:"Cuide do seu corpo!"},
    ],medio:[
      {tipo:"texto",texto:"Nosso corpo é incrível! Ele tem muitas partes que trabalham juntas."},
      {tipo:"destaque",itens:["🧠 Cérebro — pensa e controla tudo","❤️ Coração — bombeia o sangue","🫁 Pulmão — respira o ar","🦴 Ossos — sustentam o corpo","💪 Músculo — movimenta o corpo"]},
      {tipo:"dica",texto:"Cuide do seu corpo com comida saudável, exercício e sono!"},
    ],avancado:[
      {tipo:"texto",texto:"O corpo humano é organizado em sistemas: cada sistema tem órgãos com funções específicas que trabalham em conjunto."},
      {tipo:"destaque",itens:["Sistema digestório: boca→esôfago→estômago→intestinos","Sistema respiratório: nariz→faringe→laringe→pulmões","Sistema circulatório: coração, artérias, veias, capilares","Sistema nervoso: encéfalo, medula, nervos"]},
      {tipo:"dica",texto:"O coração bate em média 70 vezes por minuto, bombeando 5 litros de sangue a cada minuto!"},
    ]},
    {titulo:"Animais",emoji:"🐾",facil:[
      {tipo:"texto",texto:"Os animais vivem em vários lugares."},
      {tipo:"destaque",itens:["🦁 Leão — terra","🐟 Peixe — água","🦅 Águia — ar"]},
      {tipo:"dica",texto:"Animais precisam de cuidado!"},
    ],medio:[
      {tipo:"texto",texto:"Os animais são seres vivos que se movem e se alimentam."},
      {tipo:"destaque",itens:["🦁 Mamíferos — têm pelos e amamentam","🐦 Aves — têm penas e asas","🐟 Peixes — vivem na água","🦎 Répteis — têm escamas","🐸 Anfíbios — vivem em dois mundos"]},
      {tipo:"dica",texto:"O ser humano também é um mamífero!"},
    ],avancado:[
      {tipo:"texto",texto:"Os animais são classificados em vertebrados (com coluna vertebral) e invertebrados (sem coluna). Os vertebrados incluem mamíferos, aves, répteis, anfíbios e peixes."},
      {tipo:"destaque",itens:["Mamíferos: sangue quente, amamentam, pelos","Aves: sangue quente, penas, bico, ovíparos","Répteis: sangue frio, escamas, ovíparos","Anfíbios: metamorfose, pele úmida, 2 fases","Peixes: brânquias, escamas, aquáticos"]},
      {tipo:"dica",texto:"As aves e os mamíferos são homeotérmicos (temperatura constante), enquanto répteis, anfíbios e peixes são pecilotérmicos (dependem do ambiente)."},
    ]},
  ]},
};
const METODOS=[
  {nome:"Técnica Pomodoro",emoji:"🍅",color:"#C0392B",light:"#FDEDEC",desc:"Estude 25 minutos, descanse 5 minutos. Repita 4 vezes e faça pausa longa.",passos:["⏱️ Escolha uma tarefa","📵 Tire distrações","📚 Estude 25 minutos","☕ Descanse 5 minutos","🔄 Repita 4 vezes","🛋️ Descanse 30 minutos"],dica:"Ideal para quem se distrai facilmente!"},
  {nome:"Mapas Mentais",emoji:"🗺️",color:"#6C4FD4",light:"#EDE8FF",desc:"Coloque o tema no centro e ramifique ideias como galhos de árvore.",passos:["📄 Folha e canetas coloridas","⭕ Tema no centro","✏️ Linhas saindo","📝 Subtemas nas linhas","🖍️ Cores e desenhos","🔗 Conecte ideias!"],dica:"Ótimo para resumir e revisar!"},
  {nome:"Revisão Espaçada",emoji:"📅",color:"#16A085",light:"#E8F8F5",desc:"Revise em intervalos: 1 dia, 3 dias, 7 dias e 30 dias.",passos:["📖 Estude o conteúdo","🌙 Revise no mesmo dia","1️⃣ Revise após 1 dia","3️⃣ Revise após 3 dias","7️⃣ Revise após 1 semana","📅 Revise após 1 mês!"],dica:"A memória se fortalece com repetições espaçadas!"},
  {nome:"Ensinar para Aprender",emoji:"🧑‍🏫",color:"#E91E8C",light:"#FCE4F3",desc:"Explique o conteúdo em voz alta como se ensinasse alguém.",passos:["📚 Estude o conteúdo","🤔 Feche o livro","🗣️ Explique em voz alta","🔍 Veja o que esqueceu","📖 Revise essa parte","✅ Explique de novo!"],dica:"Se consegue explicar, você realmente aprendeu!"},
];
const SUPORTE_ITENS=[
  {pergunta:"Como usar o app?",emoji:"📱",resposta:"Use o menu na parte de baixo para navegar. Toque em qualquer botão para começar a aprender!"},
  {pergunta:"O que é o botão 🔊?",emoji:"🔊",resposta:"O botão de som lê o conteúdo em voz alta para você. Toque nele sempre que quiser ouvir!"},
  {pergunta:"Como funciona o Quiz?",emoji:"🧩",resposta:"Escolha uma das 4 opções. Verde = certo, vermelho = errado. Ganhe pontos e medalhas!"},
  {pergunta:"O que é o Modo Calmo?",emoji:"😌",resposta:"O Modo Calmo reduz cores fortes, sombras e animações. Ative nas configurações (⚙️) no topo."},
  {pergunta:"Como mudar a fonte?",emoji:"🔡",resposta:"Nas configurações (⚙️), você pode ativar a fonte para dislexia (OpenDyslexic/Lexend) e ajustar tamanho e espaçamento."},
  {pergunta:"O que são os níveis?",emoji:"🟢",resposta:"Escolha Fácil, Médio ou Avançado nas configurações. O conteúdo se adapta ao seu nível!"},
  {pergunta:"Como ganhar medalhas?",emoji:"🏅",resposta:"Acumule pontos no Quiz e nas atividades. 10 pontos = Bronze, 50 = Prata, 100 = Ouro!"},
  {pergunta:"O que é Libras?",emoji:"🤟",resposta:"Libras é a língua de sinais brasileira. No app, mostramos o sinal de cada letra e número para ajudar na inclusão!"},
];

// ════════════════════════════════════════════════════════
// UTILITÁRIOS
// ════════════════════════════════════════════════════════
function speak(text,cfg={}) {
  if(!window.speechSynthesis)return;
  window.speechSynthesis.cancel();
  const u=new SpeechSynthesisUtterance(text);
  u.lang="pt-BR";u.rate=cfg.rate||0.85;u.pitch=1.1;
  window.speechSynthesis.speak(u);
}
function shuffle(arr){return[...arr].sort(()=>Math.random()-0.5);}

// ════════════════════════════════════════════════════════
// COMPONENTES BASE
// ════════════════════════════════════════════════════════
function SpeakBtn({text,size=44}){
  const{P}=useApp();
  return(
    <button onClick={e=>{e.stopPropagation();speak(text);}}
      style={{width:size,height:size,borderRadius:"50%",background:P.primary,border:"none",
        display:"flex",alignItems:"center",justifyContent:"center",cursor:"pointer",flexShrink:0,
        boxShadow:P.shadow?`0 2px 8px ${P.primary}55`:"none"}}
      aria-label={`Ouvir: ${text}`}>
      <span style={{fontSize:size*0.42}}>🔊</span>
    </button>
  );
}

function TopBar({title,emoji,color,onBack,progress,total}){
  const{P,calmMode}=useApp();
  const c=calmMode?P.primary:color||P.primary;
  return(
    <div style={{background:c,padding:"18px 14px 14px",display:"flex",alignItems:"center",gap:10,
      borderRadius:"0 0 18px 18px",boxShadow:P.shadow?`0 4px 14px ${c}44`:"none",flexShrink:0}}>
      {onBack&&<button onClick={onBack} style={{width:42,height:42,borderRadius:12,border:"none",
        background:"rgba(255,255,255,0.25)",color:"#fff",fontSize:18,cursor:"pointer",flexShrink:0}}>←</button>}
      <div style={{flex:1}}>
        <div style={{color:"#fff",fontWeight:800,fontSize:19}}>{emoji} {title}</div>
        {progress!=null&&total&&(
          <div style={{marginTop:5}}>
            <div style={{background:"rgba(255,255,255,0.3)",borderRadius:99,height:5}}>
              <div style={{background:"#fff",borderRadius:99,height:5,width:`${(progress/total)*100}%`,transition:"width 0.3s"}}/>
            </div>
            <div style={{color:"rgba(255,255,255,0.85)",fontSize:11,marginTop:2}}>{progress} de {total}</div>
          </div>
        )}
      </div>
    </div>
  );
}

function Btn({label,onClick,disabled,primary,color,full,size="md"}){
  const{P}=useApp();
  const c=color||P.primary;
  const pad=size==="sm"?"10px 14px":size==="lg"?"18px 16px":"14px 10px";
  return(
    <button onClick={onClick} disabled={disabled} style={{
      flex:full?undefined:1,width:full?"100%":undefined,padding:pad,borderRadius:14,border:"none",
      background:disabled?"#E5E7EB":primary?c:`${c}22`,
      color:disabled?"#9CA3AF":primary?"#fff":c,
      fontSize:size==="sm"?13:15,fontWeight:700,cursor:disabled?"not-allowed":"pointer",
      boxShadow:disabled||!P.shadow?"none":`0 2px 8px ${c}33`,
    }}>{label}</button>
  );
}

// ════════════════════════════════════════════════════════
// ASSISTENTE VIRTUAL (Robô ajudante)
// ════════════════════════════════════════════════════════
function Assistente({msg,onClose}){
  const{P}=useApp();
  if(!msg)return null;
  return(
    <div style={{position:"fixed",bottom:90,left:16,right:16,maxWidth:460,margin:"0 auto",
      background:"#fff",border:`2px solid ${P.primary}`,borderRadius:20,padding:"14px 14px",
      display:"flex",gap:12,alignItems:"flex-start",zIndex:200,
      boxShadow:P.shadow?"0 8px 24px rgba(0,0,0,0.15)":"none",
      animation:"slideUp 0.3s ease"}}>
      <div style={{fontSize:36,flexShrink:0}}>🤖</div>
      <div style={{flex:1}}>
        <div style={{fontSize:13,fontWeight:800,color:P.primary,marginBottom:3}}>Assistente</div>
        <div style={{fontSize:14,color:P.text,lineHeight:1.5}}>{msg}</div>
        <button onClick={()=>speak(msg)} style={{marginTop:6,background:"none",border:"none",
          color:P.primary,fontSize:12,cursor:"pointer",fontWeight:700}}>🔊 Ouvir</button>
      </div>
      <button onClick={onClose} style={{background:"none",border:"none",fontSize:18,
        cursor:"pointer",color:P.soft,flexShrink:0,paddingTop:2}}>✕</button>
    </div>
  );
}

// ════════════════════════════════════════════════════════
// BARRA DE ROTINA VISUAL
// ════════════════════════════════════════════════════════
function RotinaBar({etapa}){
  const{P}=useApp();
  const etapas=[
    {id:"estudo",label:"Estudar",emoji:"📚"},
    {id:"atividade",label:"Atividade",emoji:"🧩"},
    {id:"conquista",label:"Conquista",emoji:"🏆"},
  ];
  return(
    <div style={{display:"flex",alignItems:"center",padding:"8px 16px",background:P.primaryLight,
      gap:0,justifyContent:"center",borderBottom:`1px solid ${P.border}`}}>
      {etapas.map((e,i)=>(
        <div key={e.id} style={{display:"flex",alignItems:"center"}}>
          <div style={{display:"flex",flexDirection:"column",alignItems:"center",gap:2,
            opacity:etapa===e.id?1:0.45}}>
            <div style={{width:32,height:32,borderRadius:"50%",
              background:etapa===e.id?P.primary:P.border,
              display:"flex",alignItems:"center",justifyContent:"center",
              fontSize:16,transition:"all 0.3s",
              boxShadow:etapa===e.id&&P.shadow?`0 2px 8px ${P.primary}55`:"none"}}>
              {e.emoji}
            </div>
            <span style={{fontSize:9,fontWeight:700,color:etapa===e.id?P.primary:P.soft}}>{e.label}</span>
          </div>
          {i<etapas.length-1&&(
            <div style={{width:28,height:2,background:P.border,margin:"0 4px",marginBottom:12}}/>
          )}
        </div>
      ))}
    </div>
  );
}

// ════════════════════════════════════════════════════════
// SISTEMA DE RECOMPENSAS / MEDALHAS
// ════════════════════════════════════════════════════════
function getMedalha(pts){
  if(pts>=100)return{nome:"Ouro",emoji:"🥇",cor:"#F1C40F",prox:null,falta:0};
  if(pts>=50)return{nome:"Prata",emoji:"🏅",cor:"#95A5A6",prox:"Ouro",falta:100-pts};
  if(pts>=10)return{nome:"Bronze",emoji:"🎖️",cor:"#CD7F32",prox:"Prata",falta:50-pts};
  return{nome:"Iniciante",emoji:"🌱",cor:"#27AE60",prox:"Bronze",falta:10-pts};
}

function MedalhaCard({pontos}){
  const{P}=useApp();
  const m=getMedalha(pontos);
  return(
    <div style={{background:"#fff",borderRadius:18,padding:"16px",border:`2px solid ${m.cor}44`,
      display:"flex",alignItems:"center",gap:14,boxShadow:P.shadow?`0 4px 16px ${m.cor}22`:"none"}}>
      <div style={{fontSize:44}}>{m.emoji}</div>
      <div style={{flex:1}}>
        <div style={{fontSize:11,color:P.soft,fontWeight:600}}>SUA MEDALHA</div>
        <div style={{fontSize:20,fontWeight:800,color:m.cor}}>{m.nome}</div>
        <div style={{fontSize:13,color:P.soft}}>⭐ {pontos} pontos</div>
        {m.prox&&<div style={{fontSize:11,color:P.soft,marginTop:2}}>
          Faltam {m.falta} pts para {m.prox}</div>}
      </div>
      <div style={{textAlign:"center"}}>
        <div style={{background:P.primaryLight,borderRadius:12,padding:"6px 10px"}}>
          <div style={{fontSize:10,color:P.soft}}>Próxima</div>
          <div style={{fontSize:18}}>{m.prox==="Ouro"?"🥇":m.prox==="Prata"?"🏅":m.prox?"🎖️":"✅"}</div>
        </div>
      </div>
    </div>
  );
}

// ════════════════════════════════════════════════════════
// CONFIGURAÇÕES / ACESSIBILIDADE
// ════════════════════════════════════════════════════════
function TelaConfiguracoes({onClose}){
  const{P,cfg,setCfg}=useApp();
  const Row=({label,children})=>(
    <div style={{display:"flex",alignItems:"center",justifyContent:"space-between",
      padding:"14px 0",borderBottom:`1px solid ${P.border}`}}>
      <span style={{fontSize:14,fontWeight:600,color:P.text}}>{label}</span>
      {children}
    </div>
  );
  const Toggle=({val,onChange})=>(
    <div onClick={()=>onChange(!val)} style={{width:48,height:26,borderRadius:13,cursor:"pointer",
      background:val?P.primary:"#D1D5DB",position:"relative",transition:"background 0.2s",flexShrink:0}}>
      <div style={{position:"absolute",top:3,left:val?22:3,width:20,height:20,borderRadius:"50%",
        background:"#fff",transition:"left 0.2s",boxShadow:"0 1px 4px rgba(0,0,0,0.2)"}}/>
    </div>
  );
  const Slider=({val,min,max,onChange,label})=>(
    <div style={{display:"flex",alignItems:"center",gap:8}}>
      <button onClick={()=>onChange(Math.max(min,val-1))} style={{width:28,height:28,borderRadius:8,
        border:`1px solid ${P.border}`,background:P.primaryLight,color:P.primary,fontWeight:800,cursor:"pointer"}}>−</button>
      <span style={{fontSize:14,fontWeight:700,color:P.primary,minWidth:28,textAlign:"center"}}>{val}{label}</span>
      <button onClick={()=>onChange(Math.min(max,val+1))} style={{width:28,height:28,borderRadius:8,
        border:`1px solid ${P.border}`,background:P.primaryLight,color:P.primary,fontWeight:800,cursor:"pointer"}}>+</button>
    </div>
  );
  return(
    <div style={{position:"fixed",inset:0,background:"rgba(0,0,0,0.5)",zIndex:300,display:"flex",
      alignItems:"flex-end",justifyContent:"center"}}>
      <div style={{background:P.bg,borderRadius:"24px 24px 0 0",width:"100%",maxWidth:480,
        maxHeight:"90vh",overflowY:"auto",padding:"0 0 32px"}}>
        <div style={{background:P.primary,padding:"20px 16px",borderRadius:"24px 24px 0 0",
          display:"flex",alignItems:"center",justifyContent:"space-between"}}>
          <span style={{color:"#fff",fontWeight:800,fontSize:18}}>⚙️ Acessibilidade</span>
          <button onClick={onClose} style={{background:"rgba(255,255,255,0.2)",border:"none",
            color:"#fff",width:36,height:36,borderRadius:10,cursor:"pointer",fontSize:18}}>✕</button>
        </div>
        <div style={{padding:"0 16px"}}>
          {/* Modo Calmo */}
          <div style={{marginTop:16,marginBottom:4,fontSize:11,fontWeight:700,color:P.soft,letterSpacing:1}}>PARA AUTISTAS</div>
          <Row label="😌 Modo Calmo (menos cores)">
            <Toggle val={cfg.calmMode} onChange={v=>setCfg(c=>({...c,calmMode:v}))}/>
          </Row>
          <Row label="🔕 Sem animações">
            <Toggle val={cfg.noAnim} onChange={v=>setCfg(c=>({...c,noAnim:v}))}/>
          </Row>
          <Row label="📍 Barra de rotina visual">
            <Toggle val={cfg.rotina} onChange={v=>setCfg(c=>({...c,rotina:v}))}/>
          </Row>
          {/* Dislexia */}
          <div style={{marginTop:16,marginBottom:4,fontSize:11,fontWeight:700,color:P.soft,letterSpacing:1}}>PARA DISLEXIA</div>
          <Row label="🔤 Fonte para dislexia (Lexend)">
            <Toggle val={cfg.dyslexiaFont} onChange={v=>setCfg(c=>({...c,dyslexiaFont:v}))}/>
          </Row>
          <Row label="📏 Tamanho da fonte">
            <Slider val={cfg.fontSize} min={14} max={24} onChange={v=>setCfg(c=>({...c,fontSize:v}))} label="px"/>
          </Row>
          <Row label="↔️ Espaçamento entre letras">
            <Slider val={cfg.letterSpacing} min={0} max={6} onChange={v=>setCfg(c=>({...c,letterSpacing:v}))} label="px"/>
          </Row>
          <Row label="↕️ Espaçamento entre linhas">
            <Slider val={cfg.lineHeight} min={14} max={24} onChange={v=>setCfg(c=>({...c,lineHeight:v}))} label="px"/>
          </Row>
          {/* Conteúdo */}
          <div style={{marginTop:16,marginBottom:4,fontSize:11,fontWeight:700,color:P.soft,letterSpacing:1}}>CONTEÚDO</div>
          <Row label="🟢 Nível de dificuldade">
            <div style={{display:"flex",gap:4}}>
              {["facil","medio","avancado"].map(n=>(
                <button key={n} onClick={()=>setCfg(c=>({...c,nivel:n}))}
                  style={{padding:"5px 9px",borderRadius:8,border:"none",fontSize:12,fontWeight:700,cursor:"pointer",
                    background:cfg.nivel===n?P.primary:P.primaryLight,color:cfg.nivel===n?"#fff":P.primary}}>
                  {n==="facil"?"🟢":n==="medio"?"🟡":"🔴"}
                </button>
              ))}
            </div>
          </Row>
          <Row label="🤟 Mostrar Libras">
            <Toggle val={cfg.libras} onChange={v=>setCfg(c=>({...c,libras:v}))}/>
          </Row>
          <Row label="🤖 Assistente virtual">
            <Toggle val={cfg.assistente} onChange={v=>setCfg(c=>({...c,assistente:v}))}/>
          </Row>
          {/* Velocidade da voz */}
          <div style={{marginTop:16,marginBottom:4,fontSize:11,fontWeight:700,color:P.soft,letterSpacing:1}}>VOZ</div>
          <Row label="🔊 Velocidade da leitura">
            <div style={{display:"flex",gap:4}}>
              {[{l:"Devagar",v:0.65},{l:"Normal",v:0.85},{l:"Rápido",v:1.1}].map(o=>(
                <button key={o.v} onClick={()=>setCfg(c=>({...c,speechRate:o.v}))}
                  style={{padding:"5px 8px",borderRadius:8,border:"none",fontSize:11,fontWeight:700,cursor:"pointer",
                    background:cfg.speechRate===o.v?P.primary:P.primaryLight,color:cfg.speechRate===o.v?"#fff":P.primary}}>
                  {o.l}
                </button>
              ))}
            </div>
          </Row>
        </div>
      </div>
    </div>
  );
}

// ════════════════════════════════════════════════════════
// LIBRAS DISPLAY
// ════════════════════════════════════════════════════════
function LibrasCard({char}){
  const{P}=useApp();
  // Usando o alfabeto manual de Libras via texto representativo
  const librasMap={
    A:"🤜",B:"✋",C:"🤏",D:"☝️",E:"🤞",F:"🖐️",G:"👉",H:"🤙",I:"🤙",
    J:"✌️",K:"🖖",L:"🤙",M:"✊",N:"✊",O:"👌",P:"👇",Q:"👌",R:"🤞",
    S:"✊",T:"✊",U:"✌️",V:"✌️",W:"🖖",X:"☝️",Z:"☝️",
  };
  return(
    <div style={{background:P.primaryLight,borderRadius:16,padding:"12px 16px",
      textAlign:"center",border:`2px solid ${P.border}`}}>
      <div style={{fontSize:11,fontWeight:700,color:P.primary,marginBottom:4}}>🤟 EM LIBRAS</div>
      <div style={{fontSize:48}}>{librasMap[char]||"🤟"}</div>
      <div style={{fontSize:11,color:P.soft,marginTop:2}}>Letra {char} em Libras</div>
    </div>
  );
}

// ════════════════════════════════════════════════════════
// MENU INFERIOR
// ════════════════════════════════════════════════════════
function BottomNav({aba,setAba}){
  const{P}=useApp();
  const items=[
    {id:"inicio",label:"Início",emoji:"🏠"},
    {id:"materiais",label:"Materiais",emoji:"📚"},
    {id:"metodos",label:"Métodos",emoji:"💡"},
    {id:"atividades",label:"Atividades",emoji:"🧩"},
    {id:"suporte",label:"Suporte",emoji:"🆘"},
  ];
  return(
    <div style={{position:"fixed",bottom:0,left:"50%",transform:"translateX(-50%)",
      width:"100%",maxWidth:480,background:P.navBg,borderTop:`2px solid ${P.navBorder}`,
      display:"flex",zIndex:100,boxShadow:P.shadow?"0 -4px 20px rgba(0,0,0,0.08)":"none"}}>
      {items.map(it=>(
        <button key={it.id} onClick={()=>{speak(it.label);setAba(it.id);}}
          style={{flex:1,padding:"10px 2px 12px",border:"none",cursor:"pointer",
            background:aba===it.id?P.primaryLight:"transparent",
            display:"flex",flexDirection:"column",alignItems:"center",gap:2,
            borderTop:aba===it.id?`3px solid ${P.primary}`:"3px solid transparent",
            transition:"all 0.15s"}}>
          <span style={{fontSize:20}}>{it.emoji}</span>
          <span style={{fontSize:9,fontWeight:700,color:aba===it.id?P.primary:P.soft,letterSpacing:0.2}}>
            {it.label}
          </span>
        </button>
      ))}
    </div>
  );
}

// ════════════════════════════════════════════════════════
// ABA: INÍCIO
// ════════════════════════════════════════════════════════
function AbaInicio({setAba,pontos}){
  const{P,cfg}=useApp();
  const m=getMedalha(pontos);
  useEffect(()=>{speak("Bem-vindo ao KEI! Kit Escolar Inclusivo!");},[]);
  const cards=[
    {id:"materiais",label:"Materiais",emoji:"📚",color:P.blue,light:P.blueLight,desc:"Português, Matemática e Ciências"},
    {id:"metodos",label:"Métodos de Estudo",emoji:"💡",color:P.primary,light:P.primaryLight,desc:"Técnicas para aprender melhor"},
    {id:"atividades",label:"Atividades",emoji:"🧩",color:P.success,light:P.successLight,desc:"Quiz e exercícios divertidos"},
    {id:"suporte",label:"Suporte",emoji:"🆘",color:P.warning,light:P.warningLight,desc:"Dúvidas e ajuda"},
  ];
  return(
    <div style={{flex:1,overflowY:"auto",paddingBottom:80}}>
      <div style={{background:cfg.calmMode?P.primary:`linear-gradient(135deg,${P.primary},#9B59B6)`,
        padding:"28px 18px 24px",textAlign:"center",borderRadius:"0 0 28px 28px",
        boxShadow:P.shadow?"0 6px 24px rgba(108,79,212,0.3)":"none"}}>
        <div style={{fontSize:52,marginBottom:6}}>🌈</div>
        <h1 style={{color:"#fff",fontSize:36,fontWeight:900,margin:"0 0 2px",letterSpacing:6}}>KEI</h1>
        <div style={{color:"rgba(255,255,255,0.75)",fontSize:11,fontWeight:600,letterSpacing:1.5,marginBottom:6}}>KIT ESCOLAR INCLUSIVO</div>
        <p style={{color:"rgba(255,255,255,0.88)",fontSize:14,margin:0}}>Aprender é divertido e para todos!</p>
        <div style={{marginTop:12,display:"inline-flex",alignItems:"center",gap:8,
          background:"rgba(255,255,255,0.2)",borderRadius:20,padding:"6px 14px"}}>
          <span style={{fontSize:20}}>{m.emoji}</span>
          <span style={{color:"#fff",fontSize:13,fontWeight:700}}>{pontos} pts — {m.nome}</span>
        </div>
      </div>
      {cfg.rotina&&<RotinaBar etapa="estudo"/>}
      <div style={{padding:"20px 14px",display:"flex",flexDirection:"column",gap:12}}>
        <MedalhaCard pontos={pontos}/>
        <div style={{fontSize:15,fontWeight:700,color:P.text,marginTop:4}}>O que fazer hoje? 👇</div>
        {cards.map(c=>(
          <button key={c.id} onClick={()=>setAba(c.id)}
            style={{background:c.light,border:`2px solid ${c.color}`,borderRadius:18,padding:"16px 16px",
              display:"flex",alignItems:"center",gap:14,cursor:"pointer",width:"100%",textAlign:"left",
              boxShadow:P.shadow?`0 3px 12px ${c.color}22`:"none",transition:cfg.noAnim?"none":"transform 0.15s"}}>
            <span style={{fontSize:38,flexShrink:0}}>{c.emoji}</span>
            <div>
              <div style={{fontSize:16,fontWeight:800,color:c.color}}>{c.label}</div>
              <div style={{fontSize:12,color:P.soft,marginTop:2}}>{c.desc}</div>
            </div>
            <span style={{marginLeft:"auto",fontSize:20,color:c.color}}>›</span>
          </button>
        ))}
      </div>
    </div>
  );
}

// ════════════════════════════════════════════════════════
// ABA: MATERIAIS
// ════════════════════════════════════════════════════════
function AbaMateriais(){
  const{P,cfg}=useApp();
  const[materia,setMateria]=useState(null);
  const[topicoIdx,setTopicoIdx]=useState(null);
  const colors={portugues:P.blue,matematica:P.orange,ciencias:P.green};
  const lights={portugues:P.blueLight,matematica:P.orangeLight,ciencias:P.greenLight};

  if(topicoIdx!=null&&materia){
    const m=MATERIAS[materia];
    const t=m.topicos[topicoIdx];
    const conteudo=t[cfg.nivel]||t.medio;
    return(
      <div style={{flex:1,overflowY:"auto",paddingBottom:80}}>
        <TopBar title={t.titulo} emoji={t.emoji} color={colors[materia]} onBack={()=>setTopicoIdx(null)}/>
        <div style={{padding:"14px 14px",display:"flex",flexDirection:"column",gap:10}}>
          {/* Badge nível */}
          <div style={{display:"inline-flex",alignItems:"center",gap:6,
            background:cfg.nivel==="facil"?P.successLight:cfg.nivel==="avancado"?P.dangerLight:P.warningLight,
            borderRadius:20,padding:"5px 12px",alignSelf:"flex-start"}}>
            <span>{cfg.nivel==="facil"?"🟢":cfg.nivel==="avancado"?"🔴":"🟡"}</span>
            <span style={{fontSize:12,fontWeight:700,color:cfg.nivel==="facil"?P.success:cfg.nivel==="avancado"?P.danger:P.warning}}>
              {cfg.nivel==="facil"?"Fácil":cfg.nivel==="avancado"?"Avançado":"Médio"}
            </span>
          </div>
          {conteudo.map((bloco,i)=>{
            if(bloco.tipo==="texto")return(
              <div key={i} style={{background:"#fff",borderRadius:16,padding:"16px",
                border:"2px solid #E5E7EB",boxShadow:P.shadow?"0 2px 8px rgba(0,0,0,0.05)":"none"}}>
                <div style={{fontSize:cfg.fontSize,color:P.text,lineHeight:1+(cfg.lineHeight/20),
                  letterSpacing:cfg.letterSpacing,
                  fontFamily:cfg.dyslexiaFont?"'Lexend','Comic Sans MS',sans-serif":undefined}}>
                  {bloco.texto}
                </div>
                <div style={{marginTop:10,display:"flex",justifyContent:"flex-end"}}>
                  <SpeakBtn text={bloco.texto} size={36}/>
                </div>
              </div>
            );
            if(bloco.tipo==="destaque")return(
              <div key={i} style={{background:lights[materia],borderRadius:16,padding:"14px",
                border:`2px solid ${colors[materia]}44`}}>
                {bloco.itens.map((item,j)=>(
                  <div key={j} style={{fontSize:cfg.fontSize,color:P.text,padding:"7px 0",
                    borderBottom:j<bloco.itens.length-1?"1px solid rgba(0,0,0,0.07)":"none",
                    lineHeight:1.5,letterSpacing:cfg.letterSpacing,
                    fontFamily:cfg.dyslexiaFont?"'Lexend','Comic Sans MS',sans-serif":undefined}}>
                    {item}
                  </div>
                ))}
              </div>
            );
            if(bloco.tipo==="dica")return(
              <div key={i} style={{background:"#FFFDE7",borderRadius:16,padding:"14px",
                border:"2px solid #F1C40F",display:"flex",gap:10,alignItems:"flex-start"}}>
                <span style={{fontSize:24,flexShrink:0}}>💡</span>
                <div style={{fontSize:cfg.fontSize,color:"#7D6608",lineHeight:1.6,
                  fontFamily:cfg.dyslexiaFont?"'Lexend','Comic Sans MS',sans-serif":undefined}}>
                  {bloco.texto}
                </div>
              </div>
            );
            return null;
          })}
          <Btn label={`← Voltar para ${MATERIAS[materia].nome}`} onClick={()=>setTopicoIdx(null)}
            primary color={colors[materia]} full/>
        </div>
      </div>
    );
  }

  if(materia){
    const m=MATERIAS[materia];
    return(
      <div style={{flex:1,overflowY:"auto",paddingBottom:80}}>
        <TopBar title={m.nome} emoji={m.emoji} color={colors[materia]} onBack={()=>setMateria(null)}/>
        <div style={{padding:"16px 14px",display:"flex",flexDirection:"column",gap:10}}>
          {m.topicos.map((t,i)=>(
            <button key={i} onClick={()=>setTopicoIdx(i)}
              style={{background:"#fff",border:`2px solid ${colors[materia]}33`,borderRadius:16,
                padding:"16px 14px",display:"flex",alignItems:"center",gap:12,cursor:"pointer",
                width:"100%",textAlign:"left",boxShadow:P.shadow?"0 2px 8px rgba(0,0,0,0.05)":"none"}}>
              <div style={{width:44,height:44,borderRadius:12,background:lights[materia],
                display:"flex",alignItems:"center",justifyContent:"center",fontSize:24,flexShrink:0}}>
                {t.emoji}
              </div>
              <div>
                <div style={{fontSize:15,fontWeight:700,color:P.text}}>{t.titulo}</div>
                <div style={{fontSize:11,color:P.soft,marginTop:1}}>Disponível em 3 níveis</div>
              </div>
              <span style={{marginLeft:"auto",fontSize:20,color:colors[materia]}}>›</span>
            </button>
          ))}
        </div>
      </div>
    );
  }

  return(
    <div style={{flex:1,overflowY:"auto",paddingBottom:80}}>
      <TopBar title="Materiais" emoji="📚" color={P.blue}/>
      <div style={{padding:"16px 14px",display:"flex",flexDirection:"column",gap:12}}>
        {Object.entries(MATERIAS).map(([k,m])=>(
          <button key={k} onClick={()=>setMateria(k)}
            style={{background:lights[k],border:`2px solid ${colors[k]}`,borderRadius:18,
              padding:"18px 16px",display:"flex",alignItems:"center",gap:14,cursor:"pointer",
              width:"100%",textAlign:"left",boxShadow:P.shadow?`0 3px 12px ${colors[k]}22`:"none"}}>
            <span style={{fontSize:42}}>{m.emoji}</span>
            <div>
              <div style={{fontSize:18,fontWeight:800,color:colors[k]}}>{m.nome}</div>
              <div style={{fontSize:12,color:P.soft,marginTop:2}}>{m.topicos.length} tópicos • 3 níveis</div>
            </div>
            <span style={{marginLeft:"auto",fontSize:22,color:colors[k]}}>›</span>
          </button>
        ))}
      </div>
    </div>
  );
}

// ════════════════════════════════════════════════════════
// ABA: MÉTODOS
// ════════════════════════════════════════════════════════
function AbaMetodos(){
  const{P,cfg}=useApp();
  const[sel,setSel]=useState(null);
  if(sel!=null){
    const m=METODOS[sel];
    return(
      <div style={{flex:1,overflowY:"auto",paddingBottom:80}}>
        <TopBar title={m.nome} emoji={m.emoji} color={m.color} onBack={()=>setSel(null)}/>
        <div style={{padding:"16px 14px",display:"flex",flexDirection:"column",gap:14}}>
          <div style={{background:"#fff",borderRadius:16,padding:"16px",border:"2px solid #E5E7EB"}}>
            <div style={{fontSize:12,fontWeight:700,color:P.soft,marginBottom:5}}>SOBRE ESTA TÉCNICA</div>
            <div style={{fontSize:cfg.fontSize,color:P.text,lineHeight:1.7,
              fontFamily:cfg.dyslexiaFont?"'Lexend','Comic Sans MS',sans-serif":undefined}}>{m.desc}</div>
            <div style={{marginTop:10,display:"flex",justifyContent:"flex-end"}}>
              <SpeakBtn text={m.desc}/>
            </div>
          </div>
          <div style={{background:m.light,borderRadius:16,padding:"14px",border:`2px solid ${m.color}44`}}>
            <div style={{fontSize:13,fontWeight:800,color:m.color,marginBottom:10}}>📋 PASSO A PASSO:</div>
            {m.passos.map((p,i)=>(
              <div key={i} style={{display:"flex",alignItems:"flex-start",gap:10,
                padding:"9px 0",borderBottom:i<m.passos.length-1?"1px solid rgba(0,0,0,0.07)":"none"}}>
                <div style={{width:26,height:26,borderRadius:"50%",background:m.color,color:"#fff",
                  fontSize:11,fontWeight:800,display:"flex",alignItems:"center",justifyContent:"center",flexShrink:0}}>
                  {i+1}
                </div>
                <div style={{fontSize:cfg.fontSize,color:P.text,lineHeight:1.5,paddingTop:3,
                  fontFamily:cfg.dyslexiaFont?"'Lexend','Comic Sans MS',sans-serif":undefined}}>{p}</div>
              </div>
            ))}
          </div>
          <div style={{background:"#FFFDE7",borderRadius:16,padding:"14px",border:"2px solid #F1C40F",display:"flex",gap:10}}>
            <span style={{fontSize:26,flexShrink:0}}>💡</span>
            <div style={{fontSize:cfg.fontSize,color:"#7D6608",lineHeight:1.6,
              fontFamily:cfg.dyslexiaFont?"'Lexend','Comic Sans MS',sans-serif":undefined}}>{m.dica}</div>
          </div>
          <Btn label="← Voltar para Métodos" onClick={()=>setSel(null)} primary color={m.color} full/>
        </div>
      </div>
    );
  }
  return(
    <div style={{flex:1,overflowY:"auto",paddingBottom:80}}>
      <TopBar title="Métodos de Estudo" emoji="💡" color={P.primary}/>
      <div style={{padding:"16px 14px",display:"flex",flexDirection:"column",gap:12}}>
        {METODOS.map((m,i)=>(
          <button key={i} onClick={()=>setSel(i)}
            style={{background:m.light,border:`2px solid ${m.color}`,borderRadius:18,padding:"16px 14px",
              display:"flex",alignItems:"center",gap:12,cursor:"pointer",width:"100%",textAlign:"left",
              boxShadow:P.shadow?`0 3px 10px ${m.color}22`:"none"}}>
            <div style={{width:48,height:48,borderRadius:14,background:"#fff",
              display:"flex",alignItems:"center",justifyContent:"center",
              fontSize:28,flexShrink:0,border:`2px solid ${m.color}44`}}>{m.emoji}</div>
            <div style={{flex:1}}>
              <div style={{fontSize:16,fontWeight:800,color:m.color}}>{m.nome}</div>
              <div style={{fontSize:11,color:P.soft,marginTop:2,lineHeight:1.3}}>{m.desc.slice(0,55)}...</div>
            </div>
            <span style={{fontSize:20,color:m.color}}>›</span>
          </button>
        ))}
      </div>
    </div>
  );
}

// ════════════════════════════════════════════════════════
// ATIVIDADES — LETRAS
// ════════════════════════════════════════════════════════
function TelaLetras({onBack}){
  const{P,cfg}=useApp();
  const[idx,setIdx]=useState(0);
  const letra=LETRAS[idx];
  useEffect(()=>{speak(`${letra.char}. ${letra.palavra}`,{rate:cfg.speechRate});},[idx]);
  return(
    <div style={{flex:1,overflowY:"auto",paddingBottom:80}}>
      <TopBar title="Letras" emoji="🔤" color={P.primary} onBack={onBack} progress={idx+1} total={LETRAS.length}/>
      <div style={{display:"flex",flexDirection:"column",alignItems:"center",padding:"16px 14px",gap:14}}>
        <div style={{background:"#fff",borderRadius:24,padding:"24px 18px",width:"100%",maxWidth:380,
          textAlign:"center",boxShadow:P.shadow?"0 6px 24px rgba(108,79,212,0.12)":"none",
          border:`2px solid ${P.border}`}}>
          <div style={{fontSize:72,lineHeight:1}}>{letra.emoji}</div>
          <div style={{fontSize:88,fontWeight:900,color:P.primary,lineHeight:1,
            fontFamily:cfg.dyslexiaFont?"'Lexend','Comic Sans MS',sans-serif":undefined}}>
            {letra.char}
          </div>
          <div style={{fontSize:cfg.fontSize+6,fontWeight:700,color:P.text,marginTop:4,
            letterSpacing:cfg.letterSpacing,fontFamily:cfg.dyslexiaFont?"'Lexend','Comic Sans MS',sans-serif":undefined}}>
            {letra.palavra}
          </div>
          <div style={{marginTop:12,display:"flex",justifyContent:"center"}}>
            <SpeakBtn text={`${letra.char}. ${letra.palavra}`} size={48}/>
          </div>
        </div>
        <div style={{background:P.primaryLight,borderRadius:16,padding:"12px 20px",
          textAlign:"center",width:"100%",maxWidth:380}}>
          <div style={{fontSize:11,color:P.primary,fontWeight:700}}>MINÚSCULA</div>
          <div style={{fontSize:60,fontWeight:900,color:P.primary,lineHeight:1,
            fontFamily:cfg.dyslexiaFont?"'Lexend','Comic Sans MS',sans-serif":undefined}}>
            {letra.char.toLowerCase()}
          </div>
        </div>
        {cfg.libras&&<LibrasCard char={letra.char}/>}
        <div style={{display:"flex",gap:10,width:"100%",maxWidth:380}}>
          <Btn label="⬅️ Anterior" disabled={idx===0} onClick={()=>setIdx(i=>i-1)}/>
          <Btn label="Próxima ➡️" disabled={idx===LETRAS.length-1} onClick={()=>setIdx(i=>i+1)} primary/>
        </div>
        <div style={{display:"flex",gap:4,flexWrap:"wrap",justifyContent:"center",maxWidth:360}}>
          {LETRAS.map((l,i)=>(
            <button key={l.char} onClick={()=>setIdx(i)} style={{width:30,height:30,borderRadius:8,
              background:i===idx?P.primary:i<idx?P.primaryLight:"#E5E7EB",border:"none",cursor:"pointer",
              fontSize:11,fontWeight:700,color:i===idx?"#fff":i<idx?P.primary:P.soft}}>
              {l.char}
            </button>
          ))}
        </div>
      </div>
    </div>
  );
}

// ════════════════════════════════════════════════════════
// ATIVIDADES — NÚMEROS
// ════════════════════════════════════════════════════════
function TelaNumeros({onBack}){
  const{P,cfg}=useApp();
  const[idx,setIdx]=useState(0);
  const num=NUMEROS[idx];
  useEffect(()=>{speak(`${num.nome}. ${num.num}`,{rate:cfg.speechRate});},[idx]);
  return(
    <div style={{flex:1,overflowY:"auto",paddingBottom:80,background:"#FFF8F0"}}>
      <TopBar title="Números" emoji="🔢" color={P.orange} onBack={onBack} progress={idx+1} total={NUMEROS.length}/>
      <div style={{display:"flex",flexDirection:"column",alignItems:"center",padding:"16px 14px",gap:14}}>
        <div style={{background:"#fff",borderRadius:24,padding:"24px 18px",width:"100%",maxWidth:380,
          textAlign:"center",boxShadow:P.shadow?"0 6px 24px rgba(230,126,34,0.12)":"none",
          border:"2px solid #FDE8C8"}}>
          <div style={{fontSize:80,fontWeight:900,color:P.orange,lineHeight:1}}>{num.num}</div>
          <div style={{fontSize:cfg.fontSize+8,fontWeight:700,color:P.text,marginTop:4,
            fontFamily:cfg.dyslexiaFont?"'Lexend','Comic Sans MS',sans-serif":undefined}}>{num.nome}</div>
          <div style={{marginTop:12,display:"flex",justifyContent:"center"}}>
            <SpeakBtn text={`${num.nome}. ${num.num}`} size={48}/>
          </div>
        </div>
        {num.objetos.length>0&&(
          <div style={{background:"#FEF0E0",borderRadius:16,padding:"14px",width:"100%",maxWidth:380}}>
            <div style={{fontSize:11,color:P.orange,fontWeight:700,textAlign:"center",marginBottom:8}}>CONTE OS OBJETOS</div>
            <div style={{display:"flex",flexWrap:"wrap",gap:6,justifyContent:"center"}}>
              {num.objetos.map((o,i)=><span key={i} style={{fontSize:32}}>{o}</span>)}
            </div>
          </div>
        )}
        <div style={{display:"flex",gap:10,width:"100%",maxWidth:380}}>
          <Btn label="⬅️ Anterior" disabled={idx===0} onClick={()=>setIdx(i=>i-1)} color={P.orange}/>
          <Btn label="Próximo ➡️" disabled={idx===NUMEROS.length-1} onClick={()=>setIdx(i=>i+1)} primary color={P.orange}/>
        </div>
        <div style={{display:"flex",gap:6,flexWrap:"wrap",justifyContent:"center",maxWidth:360}}>
          {NUMEROS.map((n,i)=>(
            <button key={n.num} onClick={()=>setIdx(i)} style={{width:36,height:36,borderRadius:10,
              background:i===idx?P.orange:i<idx?"#FDE8C8":"#E5E7EB",border:"none",cursor:"pointer",
              fontSize:13,fontWeight:700,color:i===idx?"#fff":i<idx?P.orange:P.soft}}>
              {n.num}
            </button>
          ))}
        </div>
      </div>
    </div>
  );
}

// ════════════════════════════════════════════════════════
// ATIVIDADES — CORES
// ════════════════════════════════════════════════════════
function TelaCores({onBack}){
  const{P,cfg}=useApp();
  const[idx,setIdx]=useState(0);
  const cor=CORES[idx];
  useEffect(()=>{speak(`${cor.nome}. Como ${cor.exemplo}`,{rate:cfg.speechRate});},[idx]);
  return(
    <div style={{flex:1,overflowY:"auto",paddingBottom:80}}>
      <TopBar title="Cores" emoji="🎨" color={P.red} onBack={onBack} progress={idx+1} total={CORES.length}/>
      <div style={{display:"flex",flexDirection:"column",alignItems:"center",padding:"16px 14px",gap:14}}>
        <div style={{width:"100%",maxWidth:380,borderRadius:24,background:cor.hex,height:180,
          display:"flex",flexDirection:"column",alignItems:"center",justifyContent:"center",
          boxShadow:P.shadow?`0 8px 24px ${cor.hex}66`:"none",
          border:cor.dark?"3px solid #CBD5E1":"none"}}>
          <span style={{fontSize:48}}>{cor.emoji}</span>
          <span style={{fontSize:30,fontWeight:900,color:cor.dark?P.text:"#fff",marginTop:6,
            textShadow:cor.dark?"none":"0 2px 8px rgba(0,0,0,0.2)",
            fontFamily:cfg.dyslexiaFont?"'Lexend','Comic Sans MS',sans-serif":undefined}}>{cor.nome}</span>
        </div>
        <div style={{background:"#fff",borderRadius:16,padding:"16px",width:"100%",maxWidth:380,
          textAlign:"center",border:`2px solid ${P.border}`}}>
          <div style={{fontSize:12,color:P.soft}}>Exemplo:</div>
          <div style={{fontSize:cfg.fontSize+4,fontWeight:700,color:P.text,marginTop:3,
            fontFamily:cfg.dyslexiaFont?"'Lexend','Comic Sans MS',sans-serif":undefined}}>{cor.exemplo}</div>
          <div style={{marginTop:10,display:"flex",justifyContent:"center"}}>
            <SpeakBtn text={`${cor.nome}. Como a cor do ${cor.exemplo}`} size={48}/>
          </div>
        </div>
        <div style={{display:"flex",gap:10,width:"100%",maxWidth:380}}>
          <Btn label="⬅️ Anterior" disabled={idx===0} onClick={()=>setIdx(i=>i-1)} color={P.red}/>
          <Btn label="Próxima ➡️" disabled={idx===CORES.length-1} onClick={()=>setIdx(i=>i+1)} primary color={P.red}/>
        </div>
        <div style={{display:"flex",gap:8,flexWrap:"wrap",justifyContent:"center",maxWidth:360}}>
          {CORES.map((c,i)=>(
            <button key={c.nome} onClick={()=>setIdx(i)} style={{width:36,height:36,borderRadius:"50%",
              background:c.hex,border:i===idx?"4px solid #1A1A2E":"3px solid transparent",
              cursor:"pointer",transform:i===idx?"scale(1.2)":"scale(1)",
              boxShadow:"0 2px 6px rgba(0,0,0,0.18)",transition:"transform 0.15s"}}
              aria-label={c.nome}/>
          ))}
        </div>
      </div>
    </div>
  );
}

// ════════════════════════════════════════════════════════
// ATIVIDADES — QUIZ
// ════════════════════════════════════════════════════════
function gerarPergunta(tipo){
  if(tipo==="letras"){
    const c=LETRAS[Math.floor(Math.random()*LETRAS.length)];
    const ops=shuffle(LETRAS.filter(l=>l.char!==c.char)).slice(0,3);
    return{tipo:"letras",pergunta:`Qual letra começa "${c.palavra}"?`,fala:`Qual letra começa a palavra ${c.palavra}?`,emoji:c.emoji,correto:c.char,opcoes:shuffle([c,...ops]).map(o=>({label:o.char,value:o.char}))};
  }
  if(tipo==="numeros"){
    const c=NUMEROS[Math.floor(Math.random()*NUMEROS.length)];
    const ops=shuffle(NUMEROS.filter(n=>n.num!==c.num)).slice(0,3);
    return{tipo:"numeros",pergunta:`Qual é o número ${c.nome}?`,fala:`Qual é o número ${c.nome}?`,emoji:"🔢",correto:String(c.num),opcoes:shuffle([c,...ops]).map(o=>({label:String(o.num),value:String(o.num)}))};
  }
  const c=CORES[Math.floor(Math.random()*CORES.length)];
  const ops=shuffle(CORES.filter(x=>x.nome!==c.nome)).slice(0,3);
  return{tipo:"cores",pergunta:"Qual é essa cor?",fala:"Qual é essa cor?",corHex:c.hex,correto:c.nome,opcoes:shuffle([c,...ops]).map(o=>({label:o.nome,value:o.nome}))};
}

function TelaQuiz({onBack,onPontos}){
  const{P,cfg}=useApp();
  const[tipoIdx,setTipoIdx]=useState(0);
  const[pergunta,setPergunta]=useState(()=>gerarPergunta("letras"));
  const[resposta,setResposta]=useState(null);
  const[pontos,setPontos]=useState(0);
  const[total,setTotal]=useState(0);
  const[streak,setStreak]=useState(0);
  const[errosConsec,setErrosConsec]=useState(0);
  const[dicaBot,setDicaBot]=useState(null);
  const tipos=["letras","numeros","cores"];

  useEffect(()=>{setTimeout(()=>speak(pergunta.fala,{rate:cfg.speechRate}),400);},[pergunta]);

  function responder(v){
    if(resposta)return;
    const certo=v===pergunta.correto;
    setResposta(v);setTotal(t=>t+1);
    if(certo){
      setPontos(p=>{const np=p+1;onPontos(np);return np;});
      setStreak(s=>s+1);setErrosConsec(0);
      speak("Muito bem! Correto!",{rate:cfg.speechRate});
      setDicaBot(null);
    }else{
      setStreak(0);
      const ne=errosConsec+1;setErrosConsec(ne);
      speak(`Quase! A resposta é: ${pergunta.correto}`,{rate:cfg.speechRate});
      if(cfg.assistente&&ne>=2){
        setDicaBot(`Quer uma dica? A resposta certa é "${pergunta.correto}". Tente de novo na próxima! 😊`);
      }
    }
  }
  function proxima(){setPergunta(gerarPergunta(tipos[tipoIdx]));setResposta(null);}
  function mudarTipo(i){setTipoIdx(i);setPergunta(gerarPergunta(tipos[i]));setResposta(null);setPontos(0);setTotal(0);setStreak(0);}
  const acertos=total>0?Math.round((pontos/total)*100):0;

  return(
    <div style={{flex:1,overflowY:"auto",paddingBottom:80,background:"#F0FFF4"}}>
      <TopBar title="Quiz" emoji="🧩" color={P.success} onBack={onBack}/>
      {cfg.rotina&&<RotinaBar etapa="atividade"/>}
      {/* Placar */}
      <div style={{display:"flex",gap:8,padding:"10px 14px"}}>
        {[{l:"Pontos",v:`${pontos}/${total}`,e:"⭐"},{l:"Acertos",v:`${acertos}%`,e:"🎯"},{l:"Sequência",v:streak,e:"🔥"}].map(s=>(
          <div key={s.l} style={{flex:1,background:"#fff",borderRadius:12,padding:"9px 6px",
            textAlign:"center",border:"2px solid #D5F5E3"}}>
            <div style={{fontSize:16}}>{s.e}</div>
            <div style={{fontSize:15,fontWeight:800,color:P.success}}>{s.v}</div>
            <div style={{fontSize:9,color:P.soft}}>{s.l}</div>
          </div>
        ))}
      </div>
      {/* Tipo */}
      <div style={{display:"flex",gap:6,padding:"0 14px 10px"}}>
        {[{l:"Letras",e:"🔤"},{l:"Números",e:"🔢"},{l:"Cores",e:"🎨"}].map((t,i)=>(
          <button key={t.l} onClick={()=>mudarTipo(i)} style={{flex:1,padding:"9px 4px",borderRadius:10,border:"none",
            background:tipoIdx===i?P.success:"#E5E7EB",color:tipoIdx===i?"#fff":P.soft,
            fontWeight:700,fontSize:11,cursor:"pointer"}}>
            {t.e} {t.l}
          </button>
        ))}
      </div>
      {/* Pergunta */}
      <div style={{display:"flex",flexDirection:"column",alignItems:"center",padding:"0 14px 14px",gap:12}}>
        <div style={{background:"#fff",borderRadius:20,padding:"20px 16px",width:"100%",maxWidth:400,
          textAlign:"center",border:"2px solid #D5F5E3",boxShadow:P.shadow?"0 4px 16px rgba(46,204,113,0.1)":"none"}}>
          {pergunta.corHex&&<div style={{width:80,height:80,borderRadius:16,background:pergunta.corHex,
            margin:"0 auto 10px",border:pergunta.correto==="Branco"?"2px solid #CBD5E1":"none"}}/>}
          {!pergunta.corHex&&<div style={{fontSize:48,marginBottom:6}}>{pergunta.emoji}</div>}
          <div style={{fontSize:cfg.fontSize+2,fontWeight:700,color:P.text,lineHeight:1.35,
            fontFamily:cfg.dyslexiaFont?"'Lexend','Comic Sans MS',sans-serif":undefined}}>
            {pergunta.pergunta}
          </div>
          <div style={{marginTop:10,display:"flex",justifyContent:"center"}}>
            <SpeakBtn text={pergunta.fala} size={40}/>
          </div>
        </div>
        {/* Opções */}
        <div style={{display:"grid",gridTemplateColumns:"1fr 1fr",gap:10,width:"100%",maxWidth:400}}>
          {pergunta.opcoes.map(op=>{
            const sel=resposta===op.value,certa=op.value===pergunta.correto;
            let bg="#fff",border="2px solid #E5E7EB",color=P.text;
            if(resposta){
              if(certa){bg=P.successLight;border=`2px solid ${P.success}`;color="#1A7A4A";}
              else if(sel){bg=P.dangerLight;border=`2px solid ${P.danger}`;color:P.danger;}
            }
            return(
              <button key={op.value} onClick={()=>responder(op.value)} style={{
                padding:"14px 8px",borderRadius:14,background:bg,border,color,
                fontSize:18,fontWeight:800,cursor:resposta?"default":"pointer",
                transition:cfg.noAnim?"none":"all 0.2s",
                fontFamily:cfg.dyslexiaFont?"'Lexend','Comic Sans MS',sans-serif":undefined}}>
                {certa&&resposta?"✅ ":sel&&!certa?"❌ ":""}{op.label}
              </button>
            );
          })}
        </div>
        {resposta&&(
          <button onClick={proxima} style={{width:"100%",maxWidth:400,padding:"15px",
            background:P.success,border:"none",borderRadius:14,color:"#fff",
            fontSize:16,fontWeight:800,cursor:"pointer"}}>
            Próxima Pergunta ➡️
          </button>
        )}
      </div>
      {cfg.assistente&&dicaBot&&<Assistente msg={dicaBot} onClose={()=>setDicaBot(null)}/>}
    </div>
  );
}

// ════════════════════════════════════════════════════════
// ATIVIDADES — ESTUDO RÁPIDO (5 MIN)
// ════════════════════════════════════════════════════════
function EstudoRapido({onBack,onPontos}){
  const{P,cfg}=useApp();
  const TOTAL=5;
  const[idx,setIdx]=useState(0);
  const[resposta,setResposta]=useState(null);
  const[acertos,setAcertos]=useState(0);
  const[fim,setFim]=useState(false);
  const[tempo,setTempo]=useState(300);
  const timerRef=useRef(null);
  const[perguntas]=useState(()=>Array.from({length:TOTAL},(_,i)=>gerarPergunta(["letras","numeros","cores"][i%3])));

  useEffect(()=>{
    timerRef.current=setInterval(()=>{
      setTempo(t=>{if(t<=1){clearInterval(timerRef.current);setFim(true);return 0;}return t-1;});
    },1000);
    return()=>clearInterval(timerRef.current);
  },[]);

  const p=perguntas[idx];
  const mm=Math.floor(tempo/60);
  const ss=String(tempo%60).padStart(2,"0");

  function responder(v){
    if(resposta)return;
    const certo=v===p.correto;
    setResposta(v);
    if(certo){setAcertos(a=>a+1);speak("Correto!",{rate:cfg.speechRate});}
    else speak("Errou!",{rate:cfg.speechRate});
  }
  function proxima(){
    if(idx===TOTAL-1){clearInterval(timerRef.current);setFim(true);}
    else{setIdx(i=>i+1);setResposta(null);}
  }

  if(fim){
    const pts=acertos*2;
    onPontos(pts);
    return(
      <div style={{flex:1,overflowY:"auto",paddingBottom:80}}>
        <TopBar title="Estudo Rápido" emoji="⚡" color={P.primary} onBack={onBack}/>
        <div style={{display:"flex",flexDirection:"column",alignItems:"center",padding:"32px 16px",gap:18}}>
          <div style={{fontSize:72}}>🎉</div>
          <div style={{fontSize:24,fontWeight:900,color:P.primary}}>Sessão Concluída!</div>
          {cfg.rotina&&<RotinaBar etapa="conquista"/>}
          <div style={{background:"#fff",borderRadius:20,padding:"24px",width:"100%",maxWidth:360,
            textAlign:"center",border:`2px solid ${P.border}`}}>
            <div style={{fontSize:14,color:P.soft}}>Você acertou</div>
            <div style={{fontSize:48,fontWeight:900,color:P.success}}>{acertos}/{TOTAL}</div>
            <div style={{fontSize:14,color:P.soft,marginTop:4}}>+{pts} pontos ganhos!</div>
          </div>
          <MedalhaCard pontos={pts}/>
          <Btn label="← Voltar" onClick={onBack} primary full/>
        </div>
      </div>
    );
  }

  return(
    <div style={{flex:1,overflowY:"auto",paddingBottom:80}}>
      <TopBar title="Estudo Rápido ⚡" emoji="⏱️" color={P.primary} onBack={onBack} progress={idx+1} total={TOTAL}/>
      <div style={{display:"flex",flexDirection:"column",alignItems:"center",padding:"14px",gap:12}}>
        <div style={{background:P.primaryLight,borderRadius:14,padding:"10px 20px",
          display:"flex",alignItems:"center",gap:10}}>
          <span style={{fontSize:20}}>⏱️</span>
          <span style={{fontSize:20,fontWeight:800,color:P.primary}}>{mm}:{ss}</span>
          <span style={{fontSize:12,color:P.soft}}>restantes</span>
        </div>
        <div style={{background:"#fff",borderRadius:20,padding:"20px 16px",width:"100%",maxWidth:400,
          textAlign:"center",border:`2px solid ${P.border}`}}>
          {p.corHex&&<div style={{width:70,height:70,borderRadius:14,background:p.corHex,margin:"0 auto 8px",border:p.correto==="Branco"?"2px solid #CBD5E1":"none"}}/>}
          {!p.corHex&&<div style={{fontSize:44,marginBottom:6}}>{p.emoji}</div>}
          <div style={{fontSize:cfg.fontSize+2,fontWeight:700,color:P.text,lineHeight:1.35}}>{p.pergunta}</div>
          <div style={{marginTop:8,display:"flex",justifyContent:"center"}}><SpeakBtn text={p.fala} size={38}/></div>
        </div>
        <div style={{display:"grid",gridTemplateColumns:"1fr 1fr",gap:10,width:"100%",maxWidth:400}}>
          {p.opcoes.map(op=>{
            const sel=resposta===op.value,certa=op.value===p.correto;
            let bg="#fff",border="2px solid #E5E7EB",color=P.text;
            if(resposta){if(certa){bg=P.successLight;border=`2px solid ${P.success}`;color="#1A7A4A";}else if(sel){bg=P.dangerLight;border=`2px solid ${P.danger}`;}}
            return(<button key={op.value} onClick={()=>responder(op.value)} style={{
              padding:"14px 8px",borderRadius:14,background:bg,border,color,
              fontSize:17,fontWeight:800,cursor:resposta?"default":"pointer"}}>
              {certa&&resposta?"✅ ":sel&&!certa?"❌ ":""}{op.label}
            </button>);
          })}
        </div>
        {resposta&&<button onClick={proxima} style={{width:"100%",maxWidth:400,padding:"14px",
          background:P.success,border:"none",borderRadius:14,color:"#fff",fontSize:16,fontWeight:800,cursor:"pointer"}}>
          {idx===TOTAL-1?"🏁 Ver Resultado":"Próxima ➡️"}
        </button>}
      </div>
    </div>
  );
}

// ════════════════════════════════════════════════════════
// ABA: ATIVIDADES
// ════════════════════════════════════════════════════════
function AbaAtividades({pontos,setPontos}){
  const{P,cfg}=useApp();
  const[sub,setSub]=useState(null);
  const addPts=useCallback(n=>setPontos(p=>p+n),[setPontos]);
  if(sub==="quiz")return<TelaQuiz onBack={()=>setSub(null)} onPontos={n=>setPontos(p=>p+n)}/>;
  if(sub==="letras")return<TelaLetras onBack={()=>setSub(null)}/>;
  if(sub==="numeros")return<TelaNumeros onBack={()=>setSub(null)}/>;
  if(sub==="cores")return<TelaCores onBack={()=>setSub(null)}/>;
  if(sub==="rapido")return<EstudoRapido onBack={()=>setSub(null)} onPontos={addPts}/>;
  const ativs=[
    {id:"rapido",label:"Estudo Rápido ⚡",emoji:"⚡",color:P.primary,light:P.primaryLight,desc:"5 perguntas em 5 minutos!",badge:"NOVO"},
    {id:"letras",label:"Letras do Alfabeto",emoji:"🔤",color:P.primary,light:P.primaryLight,desc:"Aprenda o alfabeto completo"},
    {id:"numeros",label:"Números 0 a 10",emoji:"🔢",color:P.orange,light:P.orangeLight,desc:"Aprenda e conte objetos"},
    {id:"cores",label:"As Cores",emoji:"🎨",color:P.red,light:P.redLight,desc:"Conheça as cores"},
    {id:"quiz",label:"Quiz Geral",emoji:"🧩",color:P.success,light:P.successLight,desc:"Teste seus conhecimentos"},
  ];
  return(
    <div style={{flex:1,overflowY:"auto",paddingBottom:80}}>
      <TopBar title="Atividades" emoji="🧩" color={P.success}/>
      {cfg.rotina&&<RotinaBar etapa="atividade"/>}
      <div style={{padding:"14px 14px",display:"flex",flexDirection:"column",gap:10}}>
        <MedalhaCard pontos={pontos}/>
        <div style={{height:8}}/>
        {ativs.map(a=>(
          <button key={a.id} onClick={()=>setSub(a.id)}
            style={{background:a.light,border:`2px solid ${a.color}`,borderRadius:18,padding:"18px 14px",
              display:"flex",alignItems:"center",gap:12,cursor:"pointer",width:"100%",textAlign:"left",
              boxShadow:P.shadow?`0 3px 10px ${a.color}22`:"none",position:"relative"}}>
            {a.badge&&<div style={{position:"absolute",top:10,right:10,background:P.danger,color:"#fff",
              fontSize:9,fontWeight:800,padding:"2px 6px",borderRadius:6}}>{a.badge}</div>}
            <span style={{fontSize:40}}>{a.emoji}</span>
            <div>
              <div style={{fontSize:16,fontWeight:800,color:a.color}}>{a.label}</div>
              <div style={{fontSize:12,color:P.soft,marginTop:1}}>{a.desc}</div>
            </div>
            <span style={{marginLeft:"auto",fontSize:20,color:a.color}}>›</span>
          </button>
        ))}
      </div>
    </div>
  );
}

// ════════════════════════════════════════════════════════
// ABA: SUPORTE
// ════════════════════════════════════════════════════════
function AbaSuporte(){
  const{P,cfg}=useApp();
  const[aberto,setAberto]=useState(null);
  return(
    <div style={{flex:1,overflowY:"auto",paddingBottom:80}}>
      <TopBar title="Suporte" emoji="🆘" color={P.warning}/>
      <div style={{padding:"14px 14px",display:"flex",flexDirection:"column",gap:10}}>
        <div style={{background:"#FFF3E0",borderRadius:16,padding:"14px",border:"2px solid #F39C12",display:"flex",gap:10}}>
          <span style={{fontSize:28}}>👋</span>
          <div style={{fontSize:14,color:"#7D5A00",lineHeight:1.5}}>Encontre respostas para suas dúvidas aqui!</div>
        </div>
        {SUPORTE_ITENS.map((item,i)=>(
          <div key={i}>
            <button onClick={()=>{setAberto(aberto===i?null:i);speak(item.pergunta,{rate:cfg.speechRate});}}
              style={{width:"100%",background:aberto===i?"#FFF3E0":"#fff",
                border:`2px solid ${aberto===i?P.warning:"#E5E7EB"}`,
                borderRadius:aberto===i?"16px 16px 0 0":16,padding:"14px 14px",
                cursor:"pointer",display:"flex",alignItems:"center",gap:10,textAlign:"left",
                boxShadow:P.shadow&&aberto!==i?"0 2px 6px rgba(0,0,0,0.05)":"none"}}>
              <span style={{fontSize:22}}>{item.emoji}</span>
              <span style={{flex:1,fontSize:14,fontWeight:700,color:P.text,
                fontFamily:cfg.dyslexiaFont?"'Lexend','Comic Sans MS',sans-serif":undefined}}>
                {item.pergunta}
              </span>
              <span style={{fontSize:16,color:P.soft,transform:aberto===i?"rotate(90deg)":"none",transition:"transform 0.2s"}}>›</span>
            </button>
            {aberto===i&&(
              <div style={{background:"#FFF8ED",borderRadius:"0 0 16px 16px",padding:"14px",
                border:`2px solid ${P.warning}`,borderTop:"none"}}>
                <div style={{fontSize:cfg.fontSize,color:P.text,lineHeight:1.7,
                  fontFamily:cfg.dyslexiaFont?"'Lexend','Comic Sans MS',sans-serif":undefined,
                  letterSpacing:cfg.letterSpacing}}>
                  {item.resposta}
                </div>
                <div style={{marginTop:8,display:"flex",justifyContent:"flex-end"}}>
                  <SpeakBtn text={item.resposta} size={36}/>
                </div>
              </div>
            )}
          </div>
        ))}
      </div>
    </div>
  );
}

// ════════════════════════════════════════════════════════
// RELATÓRIO DE PROGRESSO
// ════════════════════════════════════════════════════════
function TelaRelatorio({pontos,onClose}){
  const{P}=useApp();
  const m=getMedalha(pontos);
  const perc=pontos>=100?100:pontos>=50?(((pontos-50)/50)*100):pontos>=10?(((pontos-10)/40)*100):((pontos/10)*100);
  return(
    <div style={{position:"fixed",inset:0,background:"rgba(0,0,0,0.5)",zIndex:300,
      display:"flex",alignItems:"flex-end",justifyContent:"center"}}>
      <div style={{background:P.bg,borderRadius:"24px 24px 0 0",width:"100%",maxWidth:480,
        maxHeight:"85vh",overflowY:"auto",padding:"0 0 40px"}}>
        <div style={{background:P.primary,padding:"18px 16px",borderRadius:"24px 24px 0 0",
          display:"flex",alignItems:"center",justifyContent:"space-between"}}>
          <span style={{color:"#fff",fontWeight:800,fontSize:18}}>📊 Meu Progresso</span>
          <button onClick={onClose} style={{background:"rgba(255,255,255,0.2)",border:"none",
            color:"#fff",width:36,height:36,borderRadius:10,cursor:"pointer",fontSize:16}}>✕</button>
        </div>
        <div style={{padding:"16px 16px",display:"flex",flexDirection:"column",gap:14}}>
          {/* Medalha atual */}
          <MedalhaCard pontos={pontos}/>
          {/* Barra de progresso para próxima */}
          <div style={{background:"#fff",borderRadius:16,padding:"16px",border:`2px solid ${P.border}`}}>
            <div style={{display:"flex",justifyContent:"space-between",marginBottom:8}}>
              <span style={{fontSize:13,fontWeight:700,color:P.text}}>Progresso para próxima medalha</span>
              <span style={{fontSize:13,fontWeight:800,color:P.primary}}>{Math.round(perc)}%</span>
            </div>
            <div style={{background:"#E5E7EB",borderRadius:99,height:12}}>
              <div style={{background:P.primary,borderRadius:99,height:12,
                width:`${perc}%`,transition:"width 0.5s"}}/>
            </div>
          </div>
          {/* Stats */}
          <div style={{display:"grid",gridTemplateColumns:"1fr 1fr",gap:10}}>
            {[
              {label:"Total de Pontos",val:pontos,emoji:"⭐",color:P.warning},
              {label:"Medalha Atual",val:m.nome,emoji:m.emoji,color:m.cor},
              {label:"Para próxima",val:m.prox?`${m.falta} pts`:"Máximo!",emoji:"🎯",color:P.primary},
              {label:"Status",val:pontos>=100?"🏆 Campeão!":pontos>=50?"⚡ Avançando!":pontos>=10?"🌟 Ótimo início!":"🌱 Começando!",emoji:"💪",color:P.success},
            ].map(s=>(
              <div key={s.label} style={{background:"#fff",borderRadius:14,padding:"14px 12px",
                border:`2px solid ${s.color}33`,textAlign:"center"}}>
                <div style={{fontSize:22,marginBottom:4}}>{s.emoji}</div>
                <div style={{fontSize:16,fontWeight:800,color:s.color}}>{s.val}</div>
                <div style={{fontSize:10,color:P.soft,marginTop:2}}>{s.label}</div>
              </div>
            ))}
          </div>
          {/* Níveis disponíveis */}
          <div style={{background:"#fff",borderRadius:16,padding:"14px",border:`2px solid ${P.border}`}}>
            <div style={{fontSize:13,fontWeight:800,color:P.text,marginBottom:10}}>🎯 Continue melhorando:</div>
            {[{pts:10,label:"Bronze",emoji:"🎖️",cor:"#CD7F32"},{pts:50,label:"Prata",emoji:"🏅",cor:"#95A5A6"},{pts:100,label:"Ouro",emoji:"🥇",cor:"#F1C40F"}].map(nivel=>(
              <div key={nivel.label} style={{display:"flex",alignItems:"center",gap:10,padding:"7px 0",
                borderBottom:"1px solid #F0F0F0"}}>
                <span style={{fontSize:20}}>{nivel.emoji}</span>
                <span style={{fontSize:13,fontWeight:600,color:P.text}}>{nivel.label} — {nivel.pts} pts</span>
                {pontos>=nivel.pts&&<span style={{marginLeft:"auto",fontSize:14,color:P.success}}>✅</span>}
                {pontos<nivel.pts&&<span style={{marginLeft:"auto",fontSize:11,color:P.soft}}>Falta {nivel.pts-pontos} pts</span>}
              </div>
            ))}
          </div>
        </div>
      </div>
    </div>
  );
}

// ════════════════════════════════════════════════════════
// APP PRINCIPAL
// ════════════════════════════════════════════════════════
export default function App(){
  const[aba,setAba]=useState("inicio");
  const[pontos,setPontos]=useState(0);
  const[showCfg,setShowCfg]=useState(false);
  const[showRel,setShowRel]=useState(false);
  const[cfg,setCfg]=useState({
    calmMode:false, noAnim:false, rotina:false,
    dyslexiaFont:false, fontSize:16, letterSpacing:0, lineHeight:18,
    nivel:"medio", libras:false, assistente:true, speechRate:0.85,
  });

  const P=cfg.calmMode?PALETA_CALMA:PALETA_NORMAL;

  const ctx={P,cfg,setCfg,calmMode:cfg.calmMode};

  const fontImport=cfg.dyslexiaFont?
    `@import url('https://fonts.googleapis.com/css2?family=Lexend:wght@400;600;700;800&display=swap');`:"";

  return(
    <AppCtx.Provider value={ctx}>
      <style>{`
        ${fontImport}
        *{box-sizing:border-box;-webkit-tap-highlight-color:transparent;}
        body{margin:0;background:${P.bg};}
        @keyframes slideUp{from{transform:translateY(20px);opacity:0}to{transform:translateY(0);opacity:1}}
      `}</style>
      <div style={{fontFamily:cfg.dyslexiaFont?"'Lexend','Comic Sans MS',system-ui,sans-serif":"'Segoe UI',system-ui,-apple-system,sans-serif",
        maxWidth:480,margin:"0 auto",minHeight:"100vh",background:P.bg,
        display:"flex",flexDirection:"column",position:"relative"}}>
        {/* Top utility bar */}
        <div style={{background:P.card,borderBottom:`1px solid ${P.border}`,
          padding:"8px 14px",display:"flex",alignItems:"center",justifyContent:"space-between",
          flexShrink:0,boxShadow:P.shadow?"0 1px 6px rgba(0,0,0,0.06)":"none"}}>
          <div style={{display:"flex",flexDirection:"column",lineHeight:1.1}}>
              <span style={{fontSize:16,fontWeight:900,color:P.primary,letterSpacing:3}}>KEI</span>
              <span style={{fontSize:8,fontWeight:600,color:P.soft,letterSpacing:1}}>KIT ESCOLAR INCLUSIVO</span>
            </div>
          <div style={{display:"flex",gap:8}}>
            <button onClick={()=>setShowRel(true)}
              style={{background:P.primaryLight,border:"none",borderRadius:10,padding:"6px 10px",
                cursor:"pointer",fontSize:12,fontWeight:700,color:P.primary,display:"flex",gap:4,alignItems:"center"}}>
              📊 <span>Progresso</span>
            </button>
            <button onClick={()=>setShowCfg(true)}
              style={{background:P.primaryLight,border:"none",borderRadius:10,padding:"6px 12px",
                cursor:"pointer",fontSize:16,color:P.primary}}>⚙️</button>
          </div>
        </div>
        {/* Conteúdo */}
        <div style={{flex:1,display:"flex",flexDirection:"column",overflowY:"auto"}}>
          {aba==="inicio"&&<AbaInicio setAba={setAba} pontos={pontos}/>}
          {aba==="materiais"&&<AbaMateriais/>}
          {aba==="metodos"&&<AbaMetodos/>}
          {aba==="atividades"&&<AbaAtividades pontos={pontos} setPontos={setPontos}/>}
          {aba==="suporte"&&<AbaSuporte/>}
        </div>
        <BottomNav aba={aba} setAba={setAba}/>
        {showCfg&&<TelaConfiguracoes onClose={()=>setShowCfg(false)}/>}
        {showRel&&<TelaRelatorio pontos={pontos} onClose={()=>setShowRel(false)}/>}
      </div>
    </AppCtx.Provider>
  );
}