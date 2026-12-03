
<h1 align="center">👨‍💻 Bruno — Pesquisador Hacker</h1>

<p align="center">
  Explorando segurança ofensiva, automações e infraestrutura.
</p>

---

<h2>Sobre</h2>

<p>
  Nos últimos meses venho dedicando tempo à pesquisa de segurança,
  identificação e reporte responsável de vulnerabilidades em programas
  públicos e privados — de aplicações web e APIs a smart contracts DeFi,
  além de contribuições em projetos open source (de OpenSSL, Protocol Buffers,
  libpcap e libavif ao kernel Linux) e participação em CTFs e VDPs.
</p>

<p align="center">
  <img src="https://img.shields.io/github/stars/sucloudflare?style=social" />
  <a href="https://www.codefactor.io/repository/github/sucloudflare/capyber">
    <img src="https://www.codefactor.io/repository/github/sucloudflare/capyber/badge"
         alt="CodeFactor" height="150px" />
  </a>
</p>

<p>
  Este projeto reúne informações públicas relacionadas à trajetória
  de <strong>sucloudflare0x00</strong> em segurança da informação.
</p>

<p>
  Os números apresentados nesta página correspondem aos registros
  públicos disponíveis nas respectivas plataformas e podem ser
  atualizados conforme novas submissões sejam analisadas.
</p>

---

<h2>Números registrados</h2>

<div class="stats">
  <div class="stat">
    <span class="num">7</span>
    <span class="lbl">Vulnerabilidades reportadas</span>
  </div>
  <div class="stat">
    <span class="num">70%</span>
    <span class="lbl">Accuracy</span>
  </div>
  <div class="stat">
    <span class="num">1</span>
    <span class="lbl">Validada e resolvida</span>
  </div>
  <div class="stat">
    <span class="num">5</span>
    <span class="lbl">Badges / achievements</span>
  </div>
</div>

---

<h2>Plataformas</h2>

<div class="cards">

  <div class="card">
    <h3>📍 Bugcrowd</h3>
    <p class="handle">@sucloudflare0x00</p>
    <ul>
      <li>7 vulnerabilidades reportadas</li>
      <li>70% de accuracy</li>
      <li>Submission Shogun — Level 2</li>
      <li>Bounty Bee — Level 2</li>
      <li>Foco em Web Application e API Testing</li>
    </ul>
    <div class="links">
      <a href="https://bugcrowd.com/" target="_blank" rel="noopener noreferrer">
        Perfil Bugcrowd
      </a>
    </div>
  </div>

  <div class="card">
    <h3>📍 HackerOne</h3>
    <p class="handle">@sucloudflare0x00</p>
    <ul>
      <li>Vulnerabilidade registrada como validada e resolvida no Gogo VDP</li>
      <li>Report #3858295 — registro de pesquisa de segurança em análise, sem divulgação de detalhes confidenciais</li>
      <li>Badge: Insecticide</li>
      <li>Badge: TrailBlazer</li>
      <li>Badge: Good Samaritan</li>
      <li>Atuação em pesquisa de vulnerabilidades</li>
    </ul>
    <div class="links">
      <a href="https://hackerone.com/sucloudflare0x00" target="_blank" rel="noopener noreferrer">
        Perfil HackerOne
      </a>
    </div>
  </div>

</div>

---

<h2>🏅 Reconhecimentos</h2>

<table>
  <thead>
    <tr>
      <th>Data</th>
      <th>Organização</th>
      <th>Reconhecimento</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>30/10/2026</td>
      <td><strong>TP-Link Systems Inc.</strong></td>
      <td>
        Carta de agradecimento do <em>Product Security Team</em> pela divulgação responsável
        de feedback de segurança sobre um de seus produtos e serviços, destacando a
        diligência, o compromisso ético e a proatividade na comunicação do problema.
      </td>
    </tr>
  </tbody>
</table>

<p align="center">
  <img src="carta.jpeg"
       alt="Carta de agradecimento da TP-Link Systems Inc. pela divulgação responsável de segurança"
       width="600" />
  <br />
  <sub>Carta de agradecimento da TP-Link Systems Inc. — Product Security Team (30/10/2026)</sub>
</p>

---

<h2>🔐 Vulnerabilidades e achados de segurança</h2>

<table>
  <thead>
    <tr>
      <th>Alvo</th>
      <th>Achado</th>
      <th>Status</th>
    </tr>
  </thead>
  <tbody>

  <tr>
      <td><strong>mdbtools</strong></td>
      <td>
        Heap buffer overflow (off-by-one) em <code>mdb-sql</code>
        (<code>src/util/mdb-sql.c</code>), identificado por meio de
        análise de segurança e AddressSanitizer.
      </td>
      <td>
        Corrigido no upstream (branch <code>dev</code>, commit
        <code>3d19ef5</code>); tratado pelo mantenedor como bugfix comum,
        sem CVE; crédito na mensagem do commit
        (GHSA-v65c-2xmr-6vh2) e nas notas do próximo lançamento.
      </td>
    </tr>

  <tr>
      <td><strong>TP-Link</strong></td>
      <td>
        Divulgação responsável de feedback de segurança sobre produto
        e serviço da empresa.
      </td>
      <td>
        Carta de agradecimento recebida do Product Security Team (30/10/2026).
      </td>
    </tr>

  <tr>
      <td><strong>Coinbase Developer Platform</strong></td>
      <td>
        Pesquisa de segurança envolvendo controle de acesso e
        isolamento entre projetos. Detalhes técnicos preservados
        por confidencialidade.
      </td>
      <td>
        HackerOne #3858295 — aprovado em revisão preliminar,
        conforme registro informado.
      </td>
    </tr>

  <tr>
      <td><strong>NASA Launchpad (sandbox)</strong></td>
      <td>
        Pesquisa de segurança em ambiente sandbox.
        Detalhes técnicos não divulgados.
      </td>
      <td>Submetido via Bugcrowd.</td>
    </tr>

  <tr>
      <td><strong>Google Gemini</strong></td>
      <td>
        Pesquisa de segurança relacionada a comportamento de
        sistemas de inteligência artificial.
        Detalhes técnicos e payloads preservados.
      </td>
      <td>
        Relatório técnico submetido via Google Bug Hunters.
      </td>
    </tr>

   <tr>
      <td><strong>Grok (xAI)</strong></td>
      <td>
        Pesquisa de AI Safety envolvendo avaliação de comportamento
        e mecanismos de segurança.
        Detalhes técnicos preservados.
      </td>
      <td>
        Submetido ao 0DIN/Mozilla (0xC09B1204);
        triagem informada como Médio/Alto.
      </td>
    </tr>

   <tr>
      <td><strong>Origin Protocol (arm-oeth)</strong></td>
      <td>
        Pesquisa de segurança em protocolo DeFi.
        Detalhes técnicos do achado preservados.
      </td>
      <td>
        Confirmação informada por mantenedor; issue fechada como concluída.
      </td>
    </tr>

   <tr>
      <td><strong>Chainlink Payment Abstraction V2</strong> (Code4rena)</td>
      <td>
        Pesquisas de segurança em smart contracts e mecanismos
        de execução e validação de operações.
        Detalhes técnicos preservados.
      </td>
      <td>Findings submetidos.</td>
    </tr>

  <tr>
      <td><strong>Metric</strong> (Sherlock contest)</td>
      <td>
        Pesquisa de segurança envolvendo validação de preços
        e lógica de contratos inteligentes.
        Detalhes técnicos preservados.
      </td>
      <td>Issue #286 submetida.</td>
    </tr>

  <tr>
      <td><strong>OpenSSL</strong></td>
      <td>
        Double free em <code>evp_keyexch_init()</code>
        (<code>crypto/evp/exchange.c</code>).
      </td>
      <td>PRs #31393 / #31394.</td>
    </tr>

  <tr>
      <td><strong>Protocol Buffers (Google)</strong></td>
      <td>
        Pesquisa de segurança envolvendo operações de leitura
        e validação de dados em estruturas de memória.
      </td>
      <td>
        Fuzz test proposto (PR #27699); reporte enviado ao Google.
      </td>
    </tr>

   <tr>
      <td><strong>Protocol Buffers (Google OSS VRP)</strong></td>
      <td>
        Heap use-after-free no gerenciamento de iteradores
        de maps (<code>map_container.cc</code>).
      </td>
      <td>Correção mesclada no upstream.</td>
    </tr>

  <tr>
      <td><strong>cosmos/evm</strong></td>
      <td>
        Pesquisa de segurança relacionada ao gerenciamento
        de estado e execução de operações.
        Detalhes técnicos preservados.
      </td>
      <td>
        PR #1094 fechado — mantenedores não consideraram bug.
      </td>
    </tr>

  </tbody>
</table>

<p>
  <sub>
    Os registros de pesquisas privadas ou sujeitos a restrições de divulgação
    são apresentados sem informações técnicas que possam comprometer
    a confidencialidade dos programas.
  </sub>
</p>

---

<h2>🛡️ Contribuições open source relevantes em segurança</h2>

<ul>

  <li>
    <strong>AOMediaCodec/libavif</strong> —
    <a href="https://github.com/AOMediaCodec/libavif/pull/3450" target="_blank" rel="noopener noreferrer">
      PR #3450
    </a>:
    hardening do tratamento da sample table (<code>stsc</code>/<code>stss</code>)
    contra underflow de inteiro unsigned, encontrado em varredura com
    <code>-fsanitize=unsigned-integer-overflow</code>; inclui dois PoCs
    e teste de regressão (<code>AvifDecodeTest.SampleTableInvalidValues</code>)
    — aberto, aguardando CLA e revisão.
  </li>

  <li>
    <strong>AOMediaCodec/libavif</strong> —
    <a href="https://github.com/AOMediaCodec/libavif/pull/3451" target="_blank" rel="noopener noreferrer">
      PR #3451
    </a>:
    corrige overflow unsigned no acúmulo de <code>sample_count</code>
    do <code>stts</code> em <code>avifSampleTableGetImageDelta()</code>
    (acumulador <code>uint32_t</code> dava wrap e produzia timestamps
    e durações errados em sequências de imagens); acumulador passa a ser
    <code>uint64_t</code>; inclui PoC e teste de regressão
    (<code>AvifDecodeTest.SampleTableTimingAccumulationOverflow</code>)
    — aberto, aguardando CLA e revisão.
  </li>

  <li>
    <strong>the-tcpdump-group/libpcap</strong> —
    <a href="https://github.com/the-tcpdump-group/libpcap/pull/1805" target="_blank" rel="noopener noreferrer">
      PR #1805
    </a>:
    reordena as checagens de limites nas cargas
    <code>BPF_LD|BPF_IND</code> (W, H, B) em <code>bpf_filter.c</code>
    para validar antes de somar <code>X + k</code>, evitando overflow
    unsigned (ref. issue #1730) — aberto.
  </li>

  <li>
    <strong>php/frankenphp</strong> —
    <a href="https://github.com/php/frankenphp/pull/2825" target="_blank" rel="noopener noreferrer">
      PR #2825
    </a> (merged):
    documentação — <code>str_shuffle()</code> também continua a sequência
    do PRNG com seed no worker mode, pois consome o mesmo estado global
    MT19937 de <code>mt_rand()</code>/<code>shuffle()</code>/<code>array_rand()</code>.
  </li>

  <li>
    <strong>hak5/usbrubberducky-payloads</strong> —
    <a href="https://github.com/hak5/usbrubberducky-payloads/pull/583" target="_blank" rel="noopener noreferrer">
      PR #583
    </a>:
    <em>HID Sentinel IR v1.0</em>, payload defensivo que transforma
    o Rubber Ducky em um sentinela anti-BadUSB
    (detecção de USB rogue via WMI em tempo real + monitoramento
    comportamental de PowerShell), feito para o Hak5 Payload Awards
    — em revisão, alterações solicitadas já aplicadas.
  </li>

  <li>
    <strong>protocolbuffers/protobuf</strong> —
    <a href="https://github.com/protocolbuffers/protobuf/pull/27699" target="_blank" rel="noopener noreferrer">
      PR #27699
    </a>:
    fuzz test para o overflow em campos packed, cobrindo packed int32,
    fixed32, bool e fixed64.
  </li>

  <li>
    <strong>google/oss-fuzz</strong> —
    <a href="https://github.com/google/oss-fuzz/pull/15580" target="_blank" rel="noopener noreferrer">
      PR #15580
    </a>:
    alvo de fuzzing <code>protobuf-cpp</code> para o mesmo overflow
    — fechado pelos mantenedores por depender de adesão do time
    do protobuf ao OSS-Fuzz.
  </li>

  <li>
    <strong>openssl/openssl</strong> —
    <a href="https://github.com/openssl/openssl/pull/31394" target="_blank" rel="noopener noreferrer">
      PR #31394
    </a>:
    fix de double free em <code>evp_keyexch_init()</code>.
  </li>

  <li>
    <strong>rapid7/metasploit-framework</strong> —
    <a href="https://github.com/rapid7/metasploit-framework/pull/21546" target="_blank" rel="noopener noreferrer">
      PR #21546
    </a> e
    <a href="https://github.com/rapid7/metasploit-framework/pull/21545" target="_blank" rel="noopener noreferrer">
      #21545
    </a> (merged):
    atualização de documentação (msfpayload/msfencode → msfvenom)
    e correção de typos em módulos.
  </li>

</ul>

<h3>Outras contribuições open source</h3>

<p>
  PRs mesclados em <code>google/flatbuffers</code> e
  <code>calcom/cal.diy</code> (integração Office365 Video / MS Teams),
  além de PRs em <code>tscircuit</code> (schematic-trace-solver,
  pcb-viewer, sparkfun-boards, autorouter, winterspec,
  circuit-json-to-readable-netlist) e diversos repositórios
  pessoais/acadêmicos.

  Perfil completo de PRs e issues disponível no GitHub.
</p>

<h3>🚧 Em andamento</h3>

<ul>

  <li>
    <strong>Kernel Linux</strong> — patch de hardening no driver
    <code>exc3000</code> (touchscreen):
    zero-inicialização dos buffers de resposta do vendor, com revisão
    em andamento antes do envio à lista linux-input.
    Uso de IA declarado via trailer <code>Assisted-by</code>.
  </li>

  <li>
    <strong>nasa/spacewasm</strong> —
    <a href="https://github.com/nasa/spacewasm/issues/209" target="_blank" rel="noopener noreferrer">
      issue #209
    </a>:
    análise de cobertura de testes; aguardando resposta dos mantenedores
    antes de propor PRs.
  </li>

  <li>
    <strong>pypa/pip</strong> —
    <a href="https://github.com/pypa/pip/issues/14432" target="_blank" rel="noopener noreferrer">
      issue #14432
    </a>:
    discussão de melhoria relacionada ao comportamento de
    <code>pip config edit</code> e compatibilidade com
    <code>$EDITOR</code>, em discussão com os mantenedores.
  </li>

</ul>

---

<h2>Áreas de atuação</h2>

<table>
  <thead>
    <tr>
      <th>Área</th>
      <th>Classes / Stack</th>
    </tr>
  </thead>
  <tbody>

  <tr>
      <td><strong>Segurança Web</strong></td>
      <td>
        <code>IDOR</code>
        <code>CORS</code>
        <code>XSS</code>
        <code>SSRF</code>
        <code>Race Conditions</code>
      </td>
    </tr>

  <tr>
      <td><strong>API Testing</strong></td>
      <td>
        <code>Authentication</code>
        <code>Authorization</code>
        <code>Broken Access Control</code>
        <code>Business Logic</code>
      </td>
    </tr>

  <tr>
      <td><strong>Smart Contracts</strong></td>
      <td>
        <code>Solidity</code>
        <code>Foundry</code>
        <code>DeFi</code>
        <code>Slither</code>
      </td>
    </tr>

  <tr>
      <td><strong>Memory Safety / Fuzzing</strong></td>
      <td>
        <code>C/C++</code>
        <code>OSS-Fuzz</code>
        <code>AddressSanitizer</code>
        <code>UBSan</code>
        <code>Integer Overflow</code>
        <code>Heap Overflow</code>
        <code>Use-After-Free</code>
      </td>
    </tr>

   <tr>
      <td><strong>Kernel / Sistemas</strong></td>
      <td>
        <code>Linux kernel</code>
        <code>Drivers</code>
        <code>C</code>
        <code>Rust</code>
      </td>
    </tr>

  <tr>
      <td><strong>AI Safety</strong></td>
      <td>
        <code>Prompt Injection</code>
        <code>Jailbreaking</code>
        <code>Information Disclosure</code>
      </td>
    </tr>

  </tbody>
</table>

---

<h2>🛠️ Tecnologias que uso</h2>

<p align="center">
  <img src="https://skillicons.dev/icons?i=linux,cloudflare,js,nodejs,html,css,git,github,docker,python,bash,c,rust" />
</p>

---

<h2>🌐 Onde me encontrar</h2>

<p align="center">

  <a href="https://github.com/sucloudflare">
    <img src="https://img.shields.io/badge/GitHub-sucloudflare-181717?style=for-the-badge&logo=github" />
  </a>

  <a href="https://hackerone.com/sucloudflare0x00">
    <img src="https://img.shields.io/badge/HackerOne-sucloudflare0x00-494649?style=for-the-badge&logo=hackerone" />
  </a>

  <a href="https://bugcrowd.com/">
    <img src="https://img.shields.io/badge/Bugcrowd-sucloudflare0x00-FF6900?style=for-the-badge&logo=bugcrowd" />
  </a>

</p>

<blockquote align="center">
  Bora continuar caçando bugs. 🐛
</blockquote>

<p align="center">
  <sub>$ exit — sucloudflare0x00 · bug bounty hunter</sub>
</p>
```
