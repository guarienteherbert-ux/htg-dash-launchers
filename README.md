# HTG Dash — launchers universais

Launchers do **HTG Dash** para instalar em qualquer central multimídia Android (6 a 16), sem precisar das ROMs do HTG.
Os APKs ficam nas [releases](../../releases/latest).

| APK | Para quem | PIPs |
|---|---|---|
| **HTG Dash Auto** (`com.htg.dash.auto`) | Qualquer central Android | Abrem o app numa janela por cima do quadro (onde a central tem janelas livres) |
| **HTG Dash Auto Sistema** (`com.htg.dash.auto.sistema`) | Centrais com a chave de plataforma de teste do AOSP (a maioria das chinesas) | O app roda **dentro** do quadro, com toque; a launcher se configura sozinha |

Qual baixar: comece pela **Sistema**. Se a central recusar a instalação ("pacote incompatível" / "conflito de
assinatura"), ela não usa a chave do AOSP: instale a **HTG Dash Auto**.

As duas se atualizam sozinhas: uma vez por dia procuram a versão nova aqui, conferem a assinatura do `ota.json`, o
SHA-256 e o certificado do APK, e perguntam antes de instalar.

Centrais NWD com a ROM do HTG já têm a launcher completa e se atualizam pelo HTG Atualizações; estes APKs são para as
outras centrais.
