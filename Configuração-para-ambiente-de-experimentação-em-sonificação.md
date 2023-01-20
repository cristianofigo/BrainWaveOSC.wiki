Passo a passo:

1) Abrir o BrainWaveOSC e se certificar que está enviando dados (capturando em tempo real ou com playback);

![image](https://user-images.githubusercontent.com/50990/213803131-573ec84f-1377-459b-b5a7-74f0a81b9d34.png)

2) Abrir o Pd e configurar a saída Midi para LoopMIDI Port (https://www.tobias-erichsen.de/software/loopmidi.html);

![image](https://user-images.githubusercontent.com/50990/213804229-c54f6f1f-7a8a-4867-83a3-6c215c44e6ce.png)


3) Abrir o patch "a5dimensao_2midi.pd";

![image](https://user-images.githubusercontent.com/50990/213804481-d3bc8a31-05f3-4c63-b7c1-5c38e4f832be.png)

Por enquanto o patch está traduzindo apenas os parâmetros de atenção e meditação para midi, abrir o subpatch 
para editar a maneira de escalonamento de valores e mapeamento para explorar diferentes mapeamentos.

4) Abrir sunvox (https://www.warmplace.ru/soft/sunvox/) e abrir o projeto "a5dimensao.sunvox"

![image](https://user-images.githubusercontent.com/50990/213804781-faab1dd7-1d7f-4687-b0d2-ce0bc0b039f9.png)

5) Se certificar de que o Sunvox está recebendo MIDI via LoopMIDI

![image](https://user-images.githubusercontent.com/50990/213805453-72d1be14-5c83-486f-8248-999650daf6ac.png)


Ao invés do sunvox pode ser usado qualquer DAW que receba dados MIDI via LoopMIDI 
 


