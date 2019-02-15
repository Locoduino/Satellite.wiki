# Affectation des broches

L'Arduino utilisé est un Arduino Nano. Ce type d'Arduino a l'intérêt d'avoir un brochage fixe, contrairement au Pro Mini qui existe en plusieurs variantes, ce qui le rend moins adapté pour l'implanter sur une carte. Il se trouve à prix très bas, environ 2€50. Il a de plus l'avantage d'embarquer un convertisseur USB-série qui permet de télécharger le programme et d'utiliser la liaison série sans matériel additionnel.

![Arduino Nano](https://it.emcelettronica.com/wp-content/uploads/2015/02/ArduinoNanoFront.jpg)

De plus, le contrôleur CAN MCP2517FD comporte 2 broches numériques supplémentaires appelées IO0 et IO1.

Les fonctions sont numérotées à partir de 0. Nous avons donc :

- 6 servos de S0 à S5 avec fins de course de F0 à F5
- 3 servos sans fins de course de S6 à S8
- 15 LEDs de L0 à L14
- 8 détection de B0 à B7
- 4 cartes d'extension de E0 à E3

Les fonctions possibles sur les broches de l'Arduino sont données dans la table ci-dessous.

Broche | Communication    | Servo | fin de course | détection | carte d'extension | LED 
-------|------------------|-------|---------------|-----------|-------------------|-----
RX0    |     série        |       |               |           |                   | L1
TX1    |     série        |       |               |           |                   | L0
D2     | Interruption CAN |       |               |           |                   |
D3     |                  |   S0  |               |           |                   | L9
D4     | Chip select CAN  |       |               |           |                   |
D5     |                  |   S1  |               |     B2    |         EXT2      | L10
D6     |                  |   S2  |               |     B3    |         EXT3      | L6
D7     |                  |   S3  |               |           |                   | L5
D8     |                  |   S4  |               |           |                   | L3
D9     |                  |   S6  |               |     B4    |         EXT0      | L14
D10    |                  |   S7  |               |     B5    |         EXT1      | L13
D11    | SPI MOSI         |       |               |           |                   |
D12    | SPI MISO         |       |               |           |                   |
D13    | SPI SCK          |       |               |           |                   |
A0     |                  |   S5  |               |     B6    |         EXT2      | L12
A1     |                  |   S8  |               |     B7    |         EXT3      | L11
A2     |                  |       |      F5       |           |                   | L2
A3     |                  |       |      F4       |           |                   | L4
A4     | I2C SDA          |       |      F3       |           |                   | L8
A5     | I2C SCL          |       |      F2       |           |                   | L7
A6     |                  |       |      F1       |           |                   |
A7     |                  |       |      F0       |           |                   |  

Les fonctions possibles sur les deux broches numériques du MCP2517FD sont données dans la table ci-dessous

Broche | détection | carte d'extension 
-------|-----------|------------------
IO0    |   B0      |   EXT0
IO1    |   B1      |   EXT1

Attention, ces deux signaux numériques ne peuvent servir au chip select SPI des cartes d'extension EXT0 et EXT1.