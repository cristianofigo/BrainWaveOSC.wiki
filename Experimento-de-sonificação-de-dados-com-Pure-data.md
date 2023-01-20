1) Contexto

Sonificação de dados de EEG (MindWave Mobile) via conexão bluetooth. Nesse experimento foram sonificados os parâmetros de atenção e meditação. Os dados são capturados e enviados pelo aplicativo BrainWaveOSC via OSC e recebidos no Pd para mapeamento e processamento.

2) Libs

Else (via Deken)
Maxlib (via Deken)
Mapping (via Deken)
Rj-lib -> https://github.com/rjdj/rjlib
CICM TOOLS [ambipan~] -> https://github.com/porres/pd-cicm-tools


2) Mapeamento
![image](https://user-images.githubusercontent.com/50990/213813704-bd96af3d-43f2-48f7-9a54-ed6e26b2293e.png)

[maxlib/scale 0 100 0 11 0]
|
[else/changed]
|
[int]
|
[else/changed]
|
[rj/m_majorscale 60]

![image](https://user-images.githubusercontent.com/50990/213814699-09a8a7fc-e557-4f2f-a377-a73d12c9b3aa.png)

3) Sintetizadores

[s_ejun]
[s_noiz]

4) Processamento

[rjlib-master/rj/e_fbdelay mydelay 2000]

5) Espacialização
![image](https://user-images.githubusercontent.com/50990/213814639-eec13d53-77d1-4bc8-9223-7770b9e811fa.png)


