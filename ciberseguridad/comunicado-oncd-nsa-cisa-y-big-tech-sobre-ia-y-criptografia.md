# Comunicado conjunto ONCD, NSA y CISA sobre IA y criptografía, y respuesta de las Big Tech

<img src="https://blog.cloudflare.com/_emdash/api/media/file/01M8QJXW0E4RW71HTFT8ACHWK7.01M8QJXWCS3RQB5EK0Y3PXPZKR.png" alt="Portada del blog de Cloudflare: Post-quantum cryptography is still safe" width="100%" style="border-radius: 8px; max-width: 1280px;" />

**Fuente:** https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities
**Fecha archivado:** 2026-12-03
**Tipo:** Comunicado oficial

## Resumen

El 2 de diciembre de 2026, ONCD, NSA y CISA informaron que modelos de IA de frontera de empresas de EE.UU. hicieron descubrimientos matemáticos que afectan parte de la criptografía en uso. Según las agencias, no hay una amenaza inmediata ni generalizada, pero piden acelerar la migración a criptografía post-cuántica. Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI y Oracle respaldaron el pedido en un comunicado conjunto.

## El comunicado del gobierno (ONCD, NSA y CISA)

- **Título:** *Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities*. Subtítulo: *Importance of Coordination Across Industries to Protect our Digital Infrastructure and the American People*.
- **Firmantes:** Office of the National Cyber Director (Casa Blanca), National Security Agency y Cybersecurity and Infrastructure Security Agency.
- **Qué pasó:** los modelos de frontera, que el gobierno llama "Super Intelligence (SI)", resolvieron problemas matemáticos complejos que estaban sin resolver. Las empresas de IA de EE.UU. comunicaron hallazgos que afectan la seguridad de parte de la criptografía en uso.
- **Evaluación:** consultada con esas empresas, la conclusión es que los avances "do not present an immediate and widespread threat to that cryptography". El comunicado advierte que la amenaza puede crecer a medida que la IA avance y que criminales y adversarios la terminarán usando.
- **Qué no dice:** no nombra empresas, algoritmos ni plazos nuevos.
- **Marco normativo:** la Orden Ejecutiva 14412, *Securing the Nation Against Advanced Cryptographic Attacks*, firmada en junio de 2026, ya buscaba acelerar la migración a criptografía post-cuántica.
- **Llamados a la acción** (generales, sin pasos numerados):
  - Industria y gobierno deben actualizar rápido la infraestructura digital y las capacidades de ciberseguridad.
  - El gobierno trabaja con desarrolladores de IA, proveedores de nube, diseñadores y fabricantes de semiconductores e infraestructura crítica para reforzar y modernizar el ecosistema digital.
  - Los operadores de infraestructura crítica deben recibir la información y las herramientas para actualizar sus sistemas.
  - Las empresas de tecnología, comunicaciones, finanzas, energía y salud deben cumplir su obligación de dar servicios seguros y resilientes.

### El comunicado aparte de la NSA, más urgente

El mismo día la NSA publicó *NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems*, junto con la guía técnica *Immediate Actions Push Toward PQC*. El tono es más duro: habla de "a significant threat to cryptographic systems protecting sensitive information". También dice que los adversarios ya guardan información cifrada para descifrarla cuando tengan la capacidad ("cosechar ahora, descifrar después"). La diferencia con el comunicado conjunto probablemente responde a horizontes de tiempo distintos.

## El comunicado de las Big Tech

- **Título:** *Joint statement on transition to post-quantum cryptography*. Publicado en anthropic.com el 2 de diciembre de 2026, con el mismo texto replicado por OpenAI y los demás firmantes.
- **Firmantes:** Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI y Oracle.
- **Qué dicen:** apoyan con fuerza la guía del gobierno de EE.UU. que pide pasar a los algoritmos de los estándares post-cuánticos del NIST y acelerar la migración "as soon as possible". Dicen que trabajan para ayudar a organizaciones y gobiernos a hacer el cambio en todo internet.
- **Qué no dicen:** no explican qué se descubrió, no ponen plazos y no nombran algoritmos afectados.
- **Declaraciones:**
  - Matthew Prince, CEO de Cloudflare: "We're not doomed, the researchers have been responsible and we have time before any potential techniques are released, but this is no longer a drill". También dijo "Do not ignore this. Do not underestimate it". Consultado sobre qué sistemas suponer afectados, señaló RSA y criptografía de curva elíptica, y habló de ir hacia estándares "post-IA".
  - Sundar Pichai, CEO de Google, celebró la coordinación de la industria.
- **Próximos pasos:** según Axios, Cloudflare y otras empresas iban a anunciar medidas el jueves 4 de diciembre de 2026.

## Contexto: qué disparó todo

- **Papers de Anthropic sobre redes (lattices), 30 de noviembre de 2026.** Son cuatro artículos matemáticos con 132 teoremas verificados por máquina en Lean 4, descubiertos por un modelo interno no publicado de Claude. Describen un algoritmo cuántico casi polinomial contra los problemas de redes estructuradas que sostienen ML-KEM y ML-DSA, los estándares post-cuánticos del NIST.
  - Anthropic dice que no tienen consecuencias prácticas para los sistemas actuales, pero que "lower our long-term confidence in structured lattices".
  - Cloudflare los calificó de "puramente teóricos". El ataque necesitaría miles de millones de qubits lógicos (hoy hay del orden de miles de qubits físicos) y, en ML-DSA, más de 2^1000 operaciones contra un objetivo de 2^128.
- **Una aclaración importante:** los papers apuntan a la criptografía post-cuántica nueva. Las advertencias de Prince sobre lo que se informó en privado apuntan a RSA y curvas elípticas, que son las que protegen hoy la mayor parte de internet. No hay evidencia pública de que alguien haya roto RSA-2048 ni las curvas elípticas que usa TLS.
- **Otros países:**
  - El NCSC del Reino Unido pide urgencia para sistemas de alto valor y "a measured approach" para el resto.
  - La ASD de Australia dice que prepararse "can't wait".
  - La BSI de Alemania dice que no puede descartarse una amenaza y que los plazos podrían acortarse mucho.

## Qué recomiendan

### Gobierno de EE.UU. y NSA

- **Migrar a los estándares post-cuánticos del NIST:** ML-KEM para intercambio de claves, ML-DSA y SLH-DSA para firmas, y la suite CNSA 2.0 para compras de sistemas de seguridad nacional.
- **Acelerar ya** en sistemas de seguridad nacional, según la NSA.
- **Inventariar y retirar algoritmos no aprobados** para uso gubernamental, incluidos algunos que se usan en sitios web, firma de software y criptomonedas. La NSA aclara que no se demostró que estén rotos.
- **Medida transitoria:** usar versiones más grandes de algoritmos clásicos, por ejemplo RSA de 3072 bits.
- **Exigir protección post-cuántica al comprar:** no hacerlo crea vulnerabilidades persistentes, sobre todo en raíces de confianza de hardware que son difíciles de actualizar durante la vida del equipo.
- **Plazos de la Orden Ejecutiva 14412:**
  - Sistemas federales de alto valor con intercambio de claves post-cuántico antes del 31 de diciembre de 2030.
  - Firmas post-cuánticas antes del 31 de diciembre de 2031.
  - Migración completa para 2035.

### Big Tech

- Seguir la guía del gobierno y del NIST y migrar lo antes posible. Las empresas se ofrecen a acompañar la migración en internet.
- Cloudflare agrega que conviene seguir migrando, aunque los papers de lattices no afecten los estándares desplegados, y que los estándares se eligen con margen de seguridad. Hoy el 73 % del tráfico humano hacia su red ya usa cifrado post-cuántico.

### Organizaciones (práctica sugerida por analistas, no por los comunicados)

- **Inventario criptográfico:** TLS, VPN, SSH, certificados, firma de código y firmware, emisores de JWT y credenciales de identidad. Lo importante es ubicar dónde la confianza depende de RSA, ECDSA o ECDH.
- **Preguntar a los proveedores:** pedir por escrito a CDN, nube y VPN su estado post-cuántico.
- **Intercambio de claves híbrido** (clásico más ML-KEM), prefiriendo ML-KEM-1024 donde se pueda.
- **Agilidad criptográfica:** poder sumar o retirar algoritmos sin cortar el servicio.
- **Contratos de compra:** cláusulas que exijan firma de firmware post-cuántica o un camino de actualización documentado.
- **Sin pánico:** no desactivar HTTPS, rotar claves en los ciclos normales y no reemplazar ML-KEM ni ML-DSA a las apuradas.

### Personas

- No hace falta cambiar configuraciones: alcanza con mantener actualizados el navegador, el teléfono y las apps de mensajería.
- Chrome ya usa ML-KEM híbrido, iMessage usa el protocolo PQ3 desde iOS 17.4 y Signal tiene protección post-cuántica desde 2023.

## Recursos clave mencionados

- **Comunicado analizado (CISA):** [Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)
- **PDF del comunicado (Casa Blanca):** [Encryption-Statement.pdf](https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf)
- **Comunicado de la NSA:** [NSA Advises Immediate Transition to Post-Quantum Cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)
- **Guía técnica de la NSA (PDF):** [Immediate Actions Push Toward PQC](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF)
- **Comunicado de las Big Tech:** [Joint statement on transition to post-quantum cryptography](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography)
- **Análisis de Cloudflare sobre los papers:** [Post-quantum cryptography is still safe](https://blog.cloudflare.com/pq-is-still-safe/)
- **Cobertura:** [The Record](https://therecord.media/cisa-oncd-nsa-cryptography-warnings-quantum-resistance-guidance) · [Digital Trends](https://www.digitaltrends.com/computing/your-passwords-and-private-chats-are-why-the-us-wants-post-quantum-encryption-sooner/) · [Fortune (papers de Anthropic)](https://fortune.com/2026/12/01/elon-musk-rsa-encryption-rumor-anthropic-claude-post-quantum-lattice-cryptography/) · [i10x: reacción de NSA, NCSC y BSI](https://i10x.ai/news/analysis-post-quantum-migration-ai-cryptanalysis-nsa-ncsc-bsi)
- **Pruebas formales de los papers:** repositorio `formal-math/lattices` en GitHub (Lean 4).
