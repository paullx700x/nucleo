# Núcleo

Ambiente de desktop experimental dentro do navegador, construído com primitives reais da Web.

## Implementado

- window manager com foco, arraste, minimizar e fechar;
- **um Web Worker real por aplicativo aberto**;
- tabela de processos baseada nos Workers ativos;
- heartbeat real (`postMessage`/`message`) para estado do processo;
- encerramento real com `worker.terminate()`;
- shell/terminal com parser próprio;
- filesystem do aplicativo persistido em `localStorage`;
- comandos `ls`, `cat`, `write`, `rm`, `ps`, `date`, `whoami`, `echo`;
- explorador de arquivos;
- bloco de notas persistente;
- taskbar e menu de aplicativos.

O estado inicial de arquivos/notas é vazio. `whoami` usa uma identidade gerada para a sessão atual, em vez de um nome pré-fabricado.

O Núcleo não afirma controlar processos ou arquivos do sistema operacional hospedeiro. Tudo que ele apresenta corresponde a recursos reais criados pelo próprio aplicativo no sandbox do navegador.