<html>
<body>
<!--StartFragment--><h1 data-section-id="bptryu" data-start="153" data-end="203">📘 Wiki – Aplicação de Gestão de Sprints com EVM</h1>
<h2 data-section-id="1mzvm6o" data-start="205" data-end="219">🎯 Objetivo</h2>
<p data-start="221" data-end="403">Aplicação para gestão de squads e acompanhamento de performance de sprints utilizando <strong data-start="307" data-end="340">Earned Value Management (EVM)</strong>, permitindo monitorar custo, prazo e eficiência em tempo real.</p>
<hr data-start="405" data-end="408">
<h1 data-section-id="ytrhzj" data-start="410" data-end="433">🔄 Fluxo da Aplicação</h1>
<hr data-start="435" data-end="438">
<h2 data-section-id="4mhz5y" data-start="440" data-end="492">🧩 Etapa 1 – Configuração de Squad (Pré-condição)</h2>
<h3 data-section-id="1dd33o1" data-start="494" data-end="509">📌 Objetivo</h3>
<p data-start="510" data-end="579">Cadastrar os membros da squad para cálculo automático do custo total.</p>
<h3 data-section-id="1955c1a" data-start="581" data-end="604">📝 Ações do Usuário</h3>
<ul data-start="605" data-end="689">
<li data-section-id="12y48vr" data-start="605" data-end="689">
Adicionar membros informando:
<ul data-start="639" data-end="689">
<li data-section-id="16xbghc" data-start="639" data-end="646">
Cargo
</li>
<li data-section-id="1yhfpha" data-start="649" data-end="657">
Função
</li>
<li data-section-id="1g69i" data-start="660" data-end="674">
Salário base
</li>
<li data-section-id="e3ej6d" data-start="677" data-end="689">
Valor/hora
</li>
</ul>
</li>
</ul>
<h3 data-section-id="1nl4amz" data-start="691" data-end="715">⚙️ Regras de Negócio</h3>
<ul data-start="716" data-end="928">
<li data-section-id="4o8m0b" data-start="716" data-end="798">
O sistema calcula automaticamente:
<ul data-start="755" data-end="798">
<li data-section-id="4eyozj" data-start="755" data-end="773">
Custo individual
</li>
<li data-section-id="19s5hk3" data-start="776" data-end="798">
Custo total da squad
</li>
</ul>
</li>
<li data-section-id="166woe0" data-start="799" data-end="844">
A tabela exibe todos os membros cadastrados
</li>
<li data-section-id="1dyf95w" data-start="845" data-end="928">
É obrigatório cadastrar <strong data-start="871" data-end="894">pelo menos 1 membro</strong> para avançar para a próxima etapa
</li>
</ul>
<h3 data-section-id="2apvci" data-start="930" data-end="946">📊 Resultado</h3>
<ul data-start="947" data-end="1022">
<li data-section-id="rcwax4" data-start="947" data-end="966">
Squad estruturada
</li>
<li data-section-id="l56ugo" data-start="967" data-end="1022">
Custo base definido para cálculos financeiros futuros
</li>
</ul>
<hr data-start="1024" data-end="1027">
<h2 data-section-id="2kpsp9" data-start="1029" data-end="1068">📅 Etapa 2 – Planejamento de Sprints</h2>
<h3 data-section-id="1dd33o1" data-start="1070" data-end="1085">📌 Objetivo</h3>
<p data-start="1086" data-end="1150">Definir estrutura macro da release e base de cálculo do projeto.</p>
<h3 data-section-id="1955c1a" data-start="1152" data-end="1175">📝 Ações do Usuário</h3>
<ul data-start="1176" data-end="1252">
<li data-section-id="qkgk0n" data-start="1176" data-end="1252">
Definir:
<ul data-start="1189" data-end="1252">
<li data-section-id="gjz6d1" data-start="1189" data-end="1209">
Pontos por release
</li>
<li data-section-id="2aphni" data-start="1212" data-end="1231">
Pontos por sprint
</li>
<li data-section-id="1cuzwca" data-start="1234" data-end="1252">
Total de sprints
</li>
</ul>
</li>
</ul>
<h3 data-section-id="1nl4amz" data-start="1254" data-end="1278">⚙️ Regras de Negócio</h3>
<ul data-start="1280" data-end="1341">
<li data-section-id="1gv6muz" data-start="1280" data-end="1341">
<strong data-start="1282" data-end="1312">BAC (Budget at Completion)</strong> é calculado automaticamente:
</li>
</ul>
<span class="katex-display"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>B</mi><mi>A</mi><mi>C</mi><mo>=</mo><mfrac><mrow><mi>C</mi><mi>u</mi><mi>s</mi><mi>t</mi><mi>o</mi><mtext>&nbsp;</mtext><mi>t</mi><mi>o</mi><mi>t</mi><mi>a</mi><mi>l</mi><mtext>&nbsp;</mtext><mi>d</mi><mi>a</mi><mtext>&nbsp;</mtext><mi>s</mi><mi>q</mi><mi>u</mi><mi>a</mi><mi>d</mi></mrow><mrow><mi>P</mi><mi>o</mi><mi>n</mi><mi>t</mi><mi>o</mi><mi>s</mi><mtext>&nbsp;</mtext><mi>d</mi><mi>a</mi><mtext>&nbsp;</mtext><mi>r</mi><mi>e</mi><mi>l</mi><mi>e</mi><mi>a</mi><mi>s</mi><mi>e</mi></mrow></mfrac></mrow><annotation encoding="application/x-tex">BAC = \frac{Custo\ total\ da\ squad}{Pontos\ da\ release}</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut"></span><span class="mord mathnormal">B</span><span class="mord mathnormal">A</span><span class="mord mathnormal">C</span><span class="mspace"></span><span class="mrel">=</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord"><span class="mopen nulldelimiter"></span><span class="mfrac"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="mord"><span class="mord mathnormal">P</span><span class="mord mathnormal">o</span><span class="mord mathnormal">n</span><span class="mord mathnormal">t</span><span class="mord mathnormal">os</span><span class="mspace">&nbsp;</span><span class="mord mathnormal">d</span><span class="mord mathnormal">a</span><span class="mspace">&nbsp;</span><span class="mord mathnormal">re</span><span class="mord mathnormal">l</span><span class="mord mathnormal">e</span><span class="mord mathnormal">a</span><span class="mord mathnormal">se</span></span></span><span><span class="pstrut"></span><span class="frac-line"></span></span><span><span class="pstrut"></span><span class="mord"><span class="mord mathnormal">C</span><span class="mord mathnormal">u</span><span class="mord mathnormal">s</span><span class="mord mathnormal">t</span><span class="mord mathnormal">o</span><span class="mspace">&nbsp;</span><span class="mord mathnormal">t</span><span class="mord mathnormal">o</span><span class="mord mathnormal">t</span><span class="mord mathnormal">a</span><span class="mord mathnormal">l</span><span class="mspace">&nbsp;</span><span class="mord mathnormal">d</span><span class="mord mathnormal">a</span><span class="mspace">&nbsp;</span><span class="mord mathnormal">s</span><span class="mord mathnormal">q</span><span class="mord mathnormal">u</span><span class="mord mathnormal">a</span><span class="mord mathnormal">d</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span><span class="mclose nulldelimiter"></span></span></span></span></span></span>
<ul data-start="1408" data-end="1488">
<li data-section-id="1ct8qc2" data-start="1408" data-end="1488">
O sistema rastreia automaticamente:
<ul data-start="1448" data-end="1488">
<li data-section-id="madag8" data-start="1448" data-end="1464">
Sprint vigente
</li>
<li data-section-id="107qn9v" data-start="1467" data-end="1488">
Progresso acumulado
</li>
</ul>
</li>
</ul>
<h3 data-section-id="2apvci" data-start="1490" data-end="1506">📊 Resultado</h3>
<ul data-start="1507" data-end="1573">
<li data-section-id="jvnvxw" data-start="1507" data-end="1533">
Planejamento estruturado
</li>
<li data-section-id="15blyjd" data-start="1534" data-end="1573">
Base para cálculo de PV e EV definida
</li>
</ul>
<hr data-start="1575" data-end="1578">
<h2 data-section-id="19zt2y2" data-start="1580" data-end="1615">🚀 Etapa 3 – Registro de Sprints</h2>
<h3 data-section-id="1dd33o1" data-start="1617" data-end="1632">📌 Objetivo</h3>
<p data-start="1633" data-end="1695">Registrar execução real e calcular indicadores de performance.</p>
<h3 data-section-id="1y34c0s" data-start="1697" data-end="1731">📝 Dados informados por Sprint</h3>
<ul data-start="1732" data-end="1825">
<li data-section-id="78jelw" data-start="1732" data-end="1751">
Pontos planejados
</li>
<li data-section-id="14dbj6k" data-start="1752" data-end="1771">
Pontos concluídos
</li>
<li data-section-id="1emblk2" data-start="1772" data-end="1807">
Pontos adicionados (scope change)
</li>
<li data-section-id="1v8khzj" data-start="1808" data-end="1825">
Custo real (AC)
</li>
</ul>
<hr data-start="1827" data-end="1830">
<h2 data-section-id="1ghw2sm" data-start="1832" data-end="1864">📈 Cálculos Automáticos (EVM)</h2>
<p data-start="1866" data-end="1919">Para cada sprint, o sistema calcula instantaneamente:</p>
<h3 data-section-id="1ruxxzm" data-start="1921" data-end="1946">🔹 PV (Planned Value)</h3>
<p data-start="1947" data-end="1975">Valor planejado até a sprint</p>
<h3 data-section-id="1y16ew2" data-start="1977" data-end="2001">🔹 EV (Earned Value)</h3>
<p data-start="2002" data-end="2047">Valor agregado com base nos pontos concluídos</p>
<h3 data-section-id="1suyn2c" data-start="2049" data-end="2072">🔹 AC (Actual Cost)</h3>
<p data-start="2073" data-end="2093">Custo real informado</p>
<h3 data-section-id="m4tioo" data-start="2095" data-end="2120">🔹 CV (Cost Variance)</h3>
<span class="katex-display"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>C</mi><mi>V</mi><mo>=</mo><mi>E</mi><mi>V</mi><mo>−</mo><mi>A</mi><mi>C</mi></mrow><annotation encoding="application/x-tex">CV = EV - AC</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut"></span><span class="mord mathnormal">C</span><span class="mord mathnormal">V</span><span class="mspace"></span><span class="mrel">=</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord mathnormal">E</span><span class="mord mathnormal">V</span><span class="mspace"></span><span class="mbin">−</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord mathnormal">A</span><span class="mord mathnormal">C</span></span></span></span></span>
<h3 data-section-id="vgty92" data-start="2141" data-end="2170">🔹 SV (Schedule Variance)</h3>
<span class="katex-display"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>S</mi><mi>V</mi><mo>=</mo><mi>E</mi><mi>V</mi><mo>−</mo><mi>P</mi><mi>V</mi></mrow><annotation encoding="application/x-tex">SV = EV - PV</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut"></span><span class="mord mathnormal">S</span><span class="mord mathnormal">V</span><span class="mspace"></span><span class="mrel">=</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord mathnormal">E</span><span class="mord mathnormal">V</span><span class="mspace"></span><span class="mbin">−</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord mathnormal">P</span><span class="mord mathnormal">V</span></span></span></span></span>
<h3 data-section-id="3ow19w" data-start="2191" data-end="2226">🔹 CPI (Cost Performance Index)</h3>
<span class="katex-display"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>C</mi><mi>P</mi><mi>I</mi><mo>=</mo><mfrac><mrow><mi>E</mi><mi>V</mi></mrow><mrow><mi>A</mi><mi>C</mi></mrow></mfrac></mrow><annotation encoding="application/x-tex">CPI = \frac{EV}{AC}</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut"></span><span class="mord mathnormal">CP</span><span class="mord mathnormal">I</span><span class="mspace"></span><span class="mrel">=</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord"><span class="mopen nulldelimiter"></span><span class="mfrac"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="mord"><span class="mord mathnormal">A</span><span class="mord mathnormal">C</span></span></span><span><span class="pstrut"></span><span class="frac-line"></span></span><span><span class="pstrut"></span><span class="mord"><span class="mord mathnormal">E</span><span class="mord mathnormal">V</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span><span class="mclose nulldelimiter"></span></span></span></span></span></span>
<h3 data-section-id="1wc5etm" data-start="2254" data-end="2293">🔹 SPI (Schedule Performance Index)</h3>
<span class="katex-display"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>S</mi><mi>P</mi><mi>I</mi><mo>=</mo><mfrac><mrow><mi>E</mi><mi>V</mi></mrow><mrow><mi>P</mi><mi>V</mi></mrow></mfrac></mrow><annotation encoding="application/x-tex">SPI = \frac{EV}{PV}</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut"></span><span class="mord mathnormal">SP</span><span class="mord mathnormal">I</span><span class="mspace"></span><span class="mrel">=</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord"><span class="mopen nulldelimiter"></span><span class="mfrac"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="mord"><span class="mord mathnormal">P</span><span class="mord mathnormal">V</span></span></span><span><span class="pstrut"></span><span class="frac-line"></span></span><span><span class="pstrut"></span><span class="mord"><span class="mord mathnormal">E</span><span class="mord mathnormal">V</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span><span class="mclose nulldelimiter"></span></span></span></span></span></span>
<hr data-start="2321" data-end="2324">
<h2 data-section-id="12rvus8" data-start="2326" data-end="2349">🚦 Status Automático</h2>
<p data-start="2351" data-end="2412">O sistema define o status da sprint com base nos indicadores:</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Condição | Status
-- | --
CPI ≥ 1 e SPI ≥ 1 | 🟢 OK
CPI < 1 ou SPI < 1 | 🟡 Atenção

</div></div>
<hr data-start="2525" data-end="2528">
<h1 data-section-id="1noi2ml" data-start="2530" data-end="2561">📊 Visualização de Resultados</h1>
<h2 data-section-id="1rakclr" data-start="2563" data-end="2600">🟢 Cards (Resumo da Última Sprint)</h2>
<p data-start="2602" data-end="2608">Exibe:</p>
<ul data-start="2610" data-end="2655">
<li data-section-id="yhmu26" data-start="2610" data-end="2614">
PV
</li>
<li data-section-id="yhmtwb" data-start="2615" data-end="2619">
EV
</li>
<li data-section-id="yhmtsa" data-start="2620" data-end="2624">
AC
</li>
<li data-section-id="yhmtr1" data-start="2625" data-end="2629">
CV
</li>
<li data-section-id="yhmu4t" data-start="2630" data-end="2634">
SV
</li>
<li data-section-id="1o4e2a" data-start="2635" data-end="2640">
CPI
</li>
<li data-section-id="1o4qoy" data-start="2641" data-end="2646">
SPI
</li>
<li data-section-id="661dj0" data-start="2647" data-end="2655">
Status
</li>
</ul>
<hr data-start="2657" data-end="2660">
<h2 data-section-id="dymgaa" data-start="2662" data-end="2686">📋 Histórico Completo</h2>
<p data-start="2688" data-end="2699">Tabela com:</p>
<ul data-start="2701" data-end="2826">
<li data-section-id="lxqnqm" data-start="2701" data-end="2719">
Número da sprint
</li>
<li data-section-id="78jelw" data-start="2720" data-end="2739">
Pontos planejados
</li>
<li data-section-id="14dbj6k" data-start="2740" data-end="2759">
Pontos concluídos
</li>
<li data-section-id="1qwwdbj" data-start="2760" data-end="2780">
Pontos adicionados
</li>
<li data-section-id="yhmtsa" data-start="2781" data-end="2785">
AC
</li>
<li data-section-id="yhmu26" data-start="2786" data-end="2790">
PV
</li>
<li data-section-id="yhmtwb" data-start="2791" data-end="2795">
EV
</li>
<li data-section-id="yhmtr1" data-start="2796" data-end="2800">
CV
</li>
<li data-section-id="yhmu4t" data-start="2801" data-end="2805">
SV
</li>
<li data-section-id="1o4e2a" data-start="2806" data-end="2811">
CPI
</li>
<li data-section-id="1o4qoy" data-start="2812" data-end="2817">
SPI
</li>
<li data-section-id="661dj0" data-start="2818" data-end="2826">
Status
</li>
</ul>
<hr data-start="2828" data-end="2831">
<h2 data-section-id="1hl3ims" data-start="2833" data-end="2858">🎨 Indicadores Visuais</h2>
<ul data-start="2860" data-end="2926">
<li data-section-id="shwx8y" data-start="2860" data-end="2893">
🟢 Verde = Performance adequada
</li>
<li data-section-id="1vu4vas" data-start="2894" data-end="2926">
🟡 Amarelo = Necessita atenção</li></ul><!--EndFragment-->
</body>
</html>