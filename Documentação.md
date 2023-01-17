Domingo 15/01/22

- Exploração e teste de vários projetos de mapeamento dos dados do mindwave mobile 2;
- BrainWaveOSC com bug na conexão pelo OSX: https://github.com/trentbrooks/BrainWaveOSC/issues/3
- Funcionando versão 0.98 no Windows 10;
- Teste com "Neuroexperimenter" no Windows ajuda a descobrir a porta COM e outros testes básicos
com o dispositivo: https://store.neurosky.com/products/neuroexperimenter?_pos=1&_sid=4e2ed2d48&_ss=r
- Conexão com Pd;
- Uso de objetos OSC da Biblioteca ELSE: https://github.com/porres/pd-else

Segunda 16/01/22

- Testes de mapeamento e sonificação com diferentes bibliotecas no Pd (else, mapping, rj, etc..)
- Problema de conexão do dispositivo com windows - continuava emparelhando o bluetooh mas os dados
não estava chegando no BrainWaveOSC, a solução é deletar o dispositivo no gerenciador de dispositivos,
reiniciar o sistema e emparelhar novamente para que o sistema reinstale os drivers 
(solução: https://support.microsoft.com/pt-br/windows/corrigir-problemas-de-bluetooth-no-windows-723e092f-03fa-858b-5c80-131ec3fba75c#WindowsVersion=Windows_10) (obs: durante o emparelhamento foi necessário emparelhar os dois
drivers que apareceram do MindWave (um como dispositivo de audio e o outro como "equipamento")
- Criação primeiro vídeo documentando.

Terça 17/01/22

- Experimento sonificação 1:
  - /attention : mapeada para pitchs de um sintetizador [s_ejun] (rjdj lib), com delay/feedback (rjdj lib)
  - / 

