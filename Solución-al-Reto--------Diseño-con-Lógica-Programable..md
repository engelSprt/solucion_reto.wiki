                                                    Solución Reto

Introducción: 

Utilizando los conocimientos adquiridos en la unidad de formación "Diseño con Lógica Programable", se nos propuso como reto crear un videojuego, utilizando como herramientas el software de processing y vivado, en cuanto a hardware, usar un sensor de acelerómetro ADXL345 para que el usuario pudiera interactuar con el juego. 



Para la creación de nuestro juego decidimos basarnos en el anime Saint Seiya o mejor conocido en Latinoamérica como "Los caballeros del Zodiaco, agregamos un soundtrack de la serie y colocamos un fondo clásico de esta. Establecimos que este juego será multijugador de dos personas por lo cual creamos dos personajes, uno con movimientos dependientes de la posición del acelerómetro, y el otro puede ser manipulado mediante teclado (teclas; 'a', 'd', 'w' y 'x'), dentro de los movimientos disponibles tenemos salto, derecha, izquierda y movimiento especial.  
En la primera parte, diseñamos los componentes que nos permitirían, obtener los datos del sensor, y al mismo tiempo enviarlos a la computadora, para posteriormente usarlos en los movimientos del personaje en el juego. 
Los componentes declarados fueron los siguientes: 

Modulo UART:
```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;


entity modulo_uart is
    Port ( 
                     CLK : in STD_LOGIC;
                     RST : in STD_LOGIC;
                     --pines de comunicaciÃ³n con PicoBlaze
                 PORT_ID : in STD_LOGIC_VECTOR (7 downto 0);
              INPUT_PORT : in STD_LOGIC_VECTOR (7 downto 0);
             OUTPUT_PORT : out STD_LOGIC_VECTOR (7 downto 0);
            WRITE_STROBE : in STD_LOGIC;
                      --pines de comunicaciÃ³n serial
                      TX : out STD_LOGIC;
                      RX : in STD_LOGIC
                      );
end modulo_uart;

architecture Behavioral of modulo_uart is
--se declaran los componentes internos
component baud_rate_clock is
    Port ( 
                    CLK : in  STD_LOGIC;
           EN_16_X_BAUD : out  STD_LOGIC
           );
end component;

component uart_tx6 is
  Port (             data_in : in std_logic_vector(7 downto 0);
                en_16_x_baud : in std_logic;
                  serial_out : out std_logic;
                buffer_write : in std_logic;
         buffer_data_present : out std_logic;
            buffer_half_full : out std_logic;
                 buffer_full : out std_logic;
                buffer_reset : in std_logic;
                         clk : in std_logic);
  end component;

component uart_rx6 is
  Port (           serial_in : in std_logic;
                en_16_x_baud : in std_logic;
                    data_out : out std_logic_vector(7 downto 0);
                 buffer_read : in std_logic;
         buffer_data_present : out std_logic;
            buffer_half_full : out std_logic;
                 buffer_full : out std_logic;
                buffer_reset : in std_logic;
                         clk : in std_logic);
  end component;
  
--declaraciÃ³n de seÃ±ales para uart_tx
signal tx_buffer_write, tx_buffer_full : std_logic;
signal tx_data_in : std_logic_vector(7 downto 0);
type fsm_tx_edos is (S1, S2);
signal fsm_tx_sig, fsm_tx_pres : fsm_tx_edos;
signal tx_busy : std_logic;
signal dato_tx_sig, dato_tx_pres : std_logic_vector(7 downto 0);
constant LEE_TX_LISTO    : std_logic_vector(7 downto 0) := X"11";
constant ESCRIBE_DATO_TX : std_logic_vector(7 downto 0) := X"12";

--declaraciÃ³n de seÃ±ales para uart_rx
signal rx_data_out : std_logic_vector(7 downto 0);
signal rx_buffer_read, rx_buffer_data_present : std_logic;
signal rx_buffer_read_pres, rx_buffer_read_sig : std_logic;
constant LEE_DATO_RX           : std_logic_vector(7 downto 0) := X"13";
constant LEE_DATO_LISTO_RX     : std_logic_vector(7 downto 0) := X"14";
constant ESCRIBE_DATO_RX_LEIDO : std_logic_vector(7 downto 0) := X"15";


--declaraciÃ³n de seÃ±ales del baud rate generator
signal s_en_16_x_baud : std_logic;

--declaraciÃ³n de seÃ±ales temporales
signal temporal_tx, temporal_rx : std_logic_vector(7 downto 0); 

begin
        baud_rate_generator : baud_rate_clock
                              port map(
                                                 CLK => CLK,
                                        EN_16_X_BAUD => s_en_16_x_baud 
                              );
                              
        uart_tx :   uart_tx6
                    port map(
                                        data_in => tx_data_in,
                                   en_16_x_baud => s_en_16_x_baud,
                                     serial_out => TX,
                                   buffer_write => tx_buffer_write,
                            buffer_data_present => open,
                               buffer_half_full => open,
                                    buffer_full => tx_buffer_full,
                                   buffer_reset => '0',
                                            clk => CLK
                    );
                    
        uart_rx :   uart_rx6
                    port map(
                                          serial_in => RX,
                                       en_16_x_baud => s_en_16_x_baud,
                                           data_out => rx_data_out,
                                        buffer_read => rx_buffer_read,
                                buffer_data_present => rx_buffer_data_present,
                                   buffer_half_full => open,
                                        buffer_full => open,
                                       buffer_reset => '0',
                                                clk => CLK 
                    );
                    
       --lectura del estado del buffer de TX y del estado de la mÃ¡quina para TX
       --lectura si hay dato RX nuevo, lectura del dato RX e informe que nuevo dato RX ha sido leÃ­do
       temporal_tx <= "0000000" & (tx_buffer_full or tx_busy);
       temporal_rx <= "0000000" & (rx_buffer_data_present);
       OUTPUT_PORT <= temporal_tx    when (PORT_ID = LEE_TX_LISTO)      else
                      temporal_rx    when (PORT_ID = LEE_DATO_LISTO_RX) else
                      rx_data_out    when (PORT_ID = LEE_DATO_RX)       else
                      (others => '0');
                      
       --escritura del dato al buffer de tx
       dato_tx_sig <= INPUT_PORT when (PORT_ID = ESCRIBE_DATO_TX and WRITE_STROBE = '1') else
                      dato_tx_pres;
                      
       --fsm para escribir un dato a tx, tx estÃ¡ siempre habilitado
       tx_data_in <= dato_tx_pres;
       maquina_tx : process(PORT_ID, WRITE_STROBE, fsm_tx_pres)
                    begin
                            --valores por omisiÃ³n
                            tx_busy <= '0';
                            fsm_tx_sig <= S1;
                            tx_buffer_write <= '0';
                            
                            case (fsm_tx_pres) is
                                 when S1 => --en espera de que se escriba el dato TX
                                            if(PORT_ID = ESCRIBE_DATO_TX and WRITE_STROBE = '1') then
                                                    fsm_tx_sig <= S2;
                                                    tx_busy <= '1';
                                            end if;
                                 when S2 => --dato listo, aplica escritura, tx aÃºn ocupado
                                            tx_busy <= '1';
                                            tx_buffer_write <= '1';
                                            
                            end case;
                    end process maquina_tx;
                    
       --informa que dato RX actual ya ha sido leÃ­do
       rx_buffer_read_sig <= '1' when (PORT_ID = ESCRIBE_DATO_RX_LEIDO and WRITE_STROBE = '1') else
                               '0';
       rx_buffer_read <= rx_buffer_read_pres;
                           
       
       --proceso secuencial              
       secuencial : process(CLK, RST)
                    begin
                            if(RST = '1') then
                                                fsm_tx_pres <= S1;
                                                dato_tx_pres <= (others => '0');
                                                rx_buffer_read_pres <= '0';
                            elsif(CLK'event and CLK = '1') then
                                                fsm_tx_pres <= fsm_tx_sig;
                                                dato_tx_pres <= dato_tx_sig;
                                                rx_buffer_read_pres <= rx_buffer_read_sig;
                            end if;
                    end process secuencial; 


end Behavioral;
```

Modulo SPI: 
```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;

-- Uncomment the following library declaration if using
-- arithmetic functions with Signed or Unsigned values
--use IEEE.NUMERIC_STD.ALL;

-- Uncomment the following library declaration if instantiating
-- any Xilinx leaf cells in this code.
--library UNISIM;
--use UNISIM.VComponents.all;

entity modulo_spi is
    Port (         CLK : in STD_LOGIC;
                   RST : in STD_LOGIC;
               PORT_ID : in STD_LOGIC_VECTOR (7 downto 0);
           OUTPUT_PORT : out STD_LOGIC_VECTOR (7 downto 0);
                  MISO : in  STD_LOGIC;                     
                  SCLK : buffer STD_LOGIC;                      
                  SS_N : buffer STD_LOGIC_VECTOR(0 DOWNTO 0);  
                  MOSI : out    STD_LOGIC);
end modulo_spi;

architecture Behavioral of modulo_spi is
--declaraciÃ³n de componentes
component pmod_accelerometer_adxl345 IS
  GENERIC(
    clk_freq   : INTEGER := 50;              --system clock frequency in MHz
    data_rate  : STD_LOGIC_VECTOR := "0100"; --data rate code to configure the accelerometer
    data_range : STD_LOGIC_VECTOR := "00");  --data range code to configure the accelerometer
  PORT(
    clk            : IN      STD_LOGIC;                      --system clock
    reset_n        : IN      STD_LOGIC;                      --active low asynchronous reset
    miso           : IN      STD_LOGIC;                      --SPI bus: master in, slave out
    sclk           : BUFFER  STD_LOGIC;                      --SPI bus: serial clock
    ss_n           : BUFFER  STD_LOGIC_VECTOR(0 DOWNTO 0);   --SPI bus: slave select
    mosi           : OUT     STD_LOGIC;                      --SPI bus: master out, slave in
    acceleration_x : OUT     STD_LOGIC_VECTOR(15 DOWNTO 0);  --x-axis acceleration data
    acceleration_y : OUT     STD_LOGIC_VECTOR(15 DOWNTO 0);  --y-axis acceleration data
    acceleration_z : OUT     STD_LOGIC_VECTOR(15 DOWNTO 0)); --z-axis acceleration data
END component;

--declaraciÃ³n de seÃ±ales
signal accel_x, accel_y, accel_z : std_logic_vector(15 downto 0);
--signal not_rst : std_logic;
constant LEE_X_LSB : std_logic_vector(7 downto 0) := X"41";
constant LEE_X_MSB : std_logic_vector(7 downto 0) := X"42";
constant LEE_Y_LSB : std_logic_vector(7 downto 0) := X"43";
constant LEE_Y_MSB : std_logic_vector(7 downto 0) := X"44";
constant LEE_Z_LSB : std_logic_vector(7 downto 0) := X"45";
constant LEE_Z_MSB : std_logic_vector(7 downto 0) := X"46";

begin
        --negaciÃ³n del RST para conectarse al pmod
        --not_rst <= not RST;
        
        pmod_accel : pmod_accelerometer_adxl345
                     generic map(
                                    clk_freq => 100,
                                    data_rate => "1101",
                                    data_range => "00"
                                )
                     port map(
                                           clk => CLK,
                                       reset_n => RST,
                                          miso => MISO,
                                          sclk => SCLK,
                                          ss_n => SS_N,
                                          mosi => MOSI,
                                acceleration_x => accel_x,
                                acceleration_y => accel_y,
                                acceleration_z => accel_z
                                );

        --acceso a los 6 bytes del accelerÃ³metro
        OUTPUT_PORT <=  accel_x(7  downto 0) when (PORT_ID = LEE_X_LSB) else
                        accel_x(15 downto 8) when (PORT_ID = LEE_X_MSB) else
                        accel_y(7  downto 0) when (PORT_ID = LEE_Y_LSB) else
                        accel_y(15 downto 8) when (PORT_ID = LEE_Y_MSB) else
                        accel_z(7  downto 0) when (PORT_ID = LEE_Z_LSB) else
                        accel_z(15 downto 8) when (PORT_ID = LEE_Z_MSB) else
                        (others => '0');
end Behavioral;

```

Registro: 

```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
use IEEE.STD_LOGIC_ARITH.ALL;
use IEEE.STD_LOGIC_UNSIGNED.ALL;


entity registro_puerto_entrada is
	 generic(
				n : integer := 8			--ancho del registro
	 );
    Port ( 
			  CLK  : in  STD_LOGIC;
              RST  : in  STD_LOGIC;
                D  : in  STD_LOGIC_VECTOR(n-1 downto 0);
                Q  : out STD_LOGIC_VECTOR(n-1 downto 0)
          );
end registro_puerto_entrada;

architecture Behavioral of registro_puerto_entrada is

signal est_pres, est_sig : std_logic_vector(n-1 downto 0);

begin
		est_sig <= D;
							
	   secuencial : process(CLK, RST)
						begin
								if(RST = '1') then est_pres <= (others => '0');
								elsif(CLK'event and CLK = '1') then
														 est_pres <= est_sig;
								end if;
						end process secuencial;
						
		Q <= est_pres;
end Behavioral;


```

PicoBlaze: 
```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;


entity embedded_kcpsm6 is
  port (                   
                             in_port : in std_logic_vector(7 downto 0);
                            out_port : out std_logic_vector(7 downto 0);
                             port_id : out std_logic_vector(7 downto 0);
                        write_strobe : out std_logic;
                                 clk : in std_logic;
                                 rst : in std_logic);
end embedded_kcpsm6;

architecture Behavioral of embedded_kcpsm6 is

component kcpsm6 
    generic(                 hwbuild : std_logic_vector(7 downto 0) := X"00";
                    interrupt_vector : std_logic_vector(11 downto 0) := X"3FF";
             scratch_pad_memory_size : integer := 64);
    port (                   address : out std_logic_vector(11 downto 0);
                         instruction : in std_logic_vector(17 downto 0);
                         bram_enable : out std_logic;
                             in_port : in std_logic_vector(7 downto 0);
                            out_port : out std_logic_vector(7 downto 0);
                             port_id : out std_logic_vector(7 downto 0);
                        write_strobe : out std_logic;
                      k_write_strobe : out std_logic;
                         read_strobe : out std_logic;
                           interrupt : in std_logic;
                       interrupt_ack : out std_logic;
                               sleep : in std_logic;
                               reset : in std_logic;
                                 clk : in std_logic);
end component;

component your_program is
    Port (      address : in std_logic_vector(11 downto 0);
            instruction : out std_logic_vector(17 downto 0);
                 enable : in std_logic;
                    clk : in std_logic);
end component;

-- Signals for connection of KCPSM6 and Program Memory.
--

signal           address : std_logic_vector(11 downto 0);
signal       instruction : std_logic_vector(17 downto 0);
signal       bram_enable : std_logic;
signal       interrupt_s : std_logic;
signal   interrupt_ack_s : std_logic;
signal      kcpsm6_sleep : std_logic;
signal      kcpsm6_reset : std_logic;

begin


processor: kcpsm6
    generic map (                 hwbuild => X"00", 
                         interrupt_vector => X"3FF",
                  scratch_pad_memory_size => 64)
    port map(      address => address,
               instruction => instruction,
               bram_enable => bram_enable,
                   port_id => port_id,
              write_strobe => write_strobe,
            k_write_strobe => open,
                  out_port => out_port,
               read_strobe => open,
                   in_port => in_port,
                 interrupt => interrupt_s,
             interrupt_ack => interrupt_ack_s,
                     sleep => kcpsm6_sleep,
                     reset => kcpsm6_reset,
                       clk => clk);
                       
program_rom: your_program                    --Name to match your PSM file
 
    port map(      address => address,      
               instruction => instruction,
                    enable => bram_enable,
                       clk => clk);

kcpsm6_reset <= rst;
kcpsm6_sleep <= '0';
interrupt_s <= interrupt_ack_s; 

end Behavioral;

```

Una vez diseñados dichos componentes, se procede a hacer la unión de los mismos mediante diseño jerárquico en un archivo llamado "top_level". 
El resultado se puede mostrar en la siguiente imagen del diagrama a bloques, en la cual podemos verificar que nuestros componentes están conectados de la manera correcta.

![image](https://user-images.githubusercontent.com/100887194/158908967-e15b2aff-1479-4020-b899-e5ebdfc1bd6f.png)

Para la parte del juego usamos processing, en la cual creamos clases para los distintos personajes, añadiéndoles características que hicieran ver el videojuego de una manera mas fluida. Para el programa principal usamos los personajes creados anteriormente, además de que añadimos una imagen y música de fondo con la finalidad de darle una mejor estética y hacer mas atractivo el videojuego.  
Ahora mostramos el código principal del display del escenario 
```c
final int WIDTH = 40;
final int HEIGHT = 5;
int[][] level = new int[HEIGHT][WIDTH];

import processing.sound.*;
SoundFile file;
String audioName = "Musica_1.mp3";
String path;

import processing.serial.*; 
 
Serial port;  
char inByte;
int val;

Player p1;
Player2 p2;

boolean right = false, left = false, up = false,x1=false,z=false;
 
 
 //SETUP/////////////////////////////
void setup() {
  size(595,420);
  //De donde va a caer
  p1 = new Player(WIDTH*5,HEIGHT*10);
  p2 = new Player2(WIDTH*10,HEIGHT*10);
  port = new Serial(this, "COM4", 9600); 

    //Musica
  path = sketchPath(audioName);
  file = new SoundFile(this, path);
  file.play();
}
void draw() {
  
  PImage bck; 
  bck = loadImage("Fondo2.png");
  background(bck);
  if (0 < port.available()){  // If data is available to read,
    val = port.read();
  }
 if (val==254){
   println(val);
     inByte='d';
     
   }
       
 else if(val==255){
   println(val);
     inByte='a';
}
 //  inByte = 'z'; 
 
   
   switch(inByte) {
    case 'd': right = true; break;
    case 'a': left = true; break;
    case 'w': up = true; break;
    case 'x': x1 = true; break;
    case 'z': z = true; break;
  
  }
p1.update(inByte);
  p1.display();
  p2.update();
  p2.display();
}//END DRAW///////////////////////////

 boolean place_free(int xx,int yy) {
   xx = int(floor(xx));
   yy = int(floor(yy));
  if (yy < height-height/8) {
      return true;
  }
  return false;
}

```
En esta parte del código se encarga de poner todo en su lugar al momento de correr el juego, y para los personajes creamos dos clases que describirían su interacción con el escenario

Tanto para la clase de player1 y player2 se uso la lógica de una maquina de estados, en este caso tenemos que cuando el personaje estuviera en estado x los personajes cambiarían al frame donde se hace ese movimiento especial, y así para los demás estados doende para el player2"a" y "left" serían izquierda, "d" y "right" derecha y "w" y "up" arriba, y en cada uno de estos estados se iban a hacer de uno a dos frames dependiendo la duración de la señal que recibía ya sea de la tarjeta Arty o del teclado 
Para el jugador 1
```c
class Player {
  int x,y;
  float xSpeed,ySpeed;
  float accel,deccel;
  float maxXspd,maxYspd;
  float xSave,ySave;
  int xRep,yRep;
  float gravity;
  float state;
  float stateRate;
  float stateShift;
  int charXShift;
  int charYShift;
  int pace;
  char pos;
  Player(int _x, int _y ) {
    x = _x;
    y = _y;
    xSpeed = 0;
    ySpeed = 0;
    accel = 0.1;
    deccel = 0.5;
    maxXspd = 2;
    maxYspd = 12;
    xSave = 0;
    ySave = 0;
    xRep = 0;
    yRep = 0;
    gravity = 0.3;
    stateRate = .1;
    stateShift = 2;
    charXShift = 22;
    charYShift = 42;
    pace = 2;
  }
  
  void update(char pos) {
    //Aqui ponemos lo que hará la imagen
    if ( (pos=='d') ) {
      xSpeed += accel;
      if ( xSpeed > maxXspd ) {
        xSpeed = maxXspd;
      }
      state = state + stateRate;
            if (state >2) {
            state =  stateRate;
           }
    }
    //MOV
    else if (pos=='a' ) {
      xSpeed -= accel;
      if ( xSpeed < -maxXspd ) {
        xSpeed = -maxXspd;
      }
      state = state - stateRate;
            if (state <-2) {
            state = - stateRate;
           }
    }
        //Movimiento especial
    else if (pos=='x' )  {
      //state=3;
      //cout<<state;
     // state=state;
     state =3;
      state = state + stateRate;
            if (state >6) {
           state =  stateRate;
           }
     }
     else if ( z)  {
      state=0;
      }
    else { //neither right or left pressed, decelerate
      state = 0;
      if ( xSpeed > 0 ) {
        xSpeed -= deccel;
        if ( xSpeed < 0 ) {
           xSpeed = 0;
        }
      }
      if ( xSpeed < 0 ) {
        xSpeed += deccel;
        if ( xSpeed > 0 ) {
           xSpeed = 0;
        }
      }
    }
     
    if ( pos=='w'){
      if ( !place_free(x,y+pace) && !place_free(x+charXShift,y+pace)) {
        ySpeed = -4.3;
      }
    }
    ySpeed += gravity;
    
    int signX = (xSpeed<0) ? -pace : pace;
    int signY = (ySpeed<0) ? -pace : pace;
                 println("signX is" + signX);
                 println("signY is" + signY);
        
    xRep += floor(abs(xSpeed));
    yRep += floor(abs(ySpeed));
                 println(xRep);
                 println("yRep is" + yRep);             
                 
    for ( ; yRep > 0; yRep-- ) {
      if ( place_free(x,y+signY) && place_free(x+charXShift,y+signY)) {
        y += signY;
      }
      else {
        ySpeed = 0;
      }
    }
    
    
    for ( ; xRep > 0; xRep-- ) {
      if ( place_free(x+signX,y-charYShift) && place_free(x+signX,y) ) {
        x += signX;
       if(x==580){
       x=0;
     }       
     if(x==-20){
       x=570;
     }       
     
  }
    else{
      xSpeed = 0;
    }
  }

  }
  void display() {//DISPLAY///////////////
    
    //LEFTA
    if (state <0 && state >=-1){
     PImage leftB; //Almacenamos la imagen
     leftB = loadImage("Andromeda_Pos5x.png");//loadImage("lefta.png");
     image(leftB, x, y-charYShift);
    }// END LEFTA
    
    //LEFTB
     else if (state <-1 && state >=-2){ 
     PImage leftB;
     leftB = loadImage("Andromeda_Pos3x.png");//loadImage("leftb.png");
     image(leftB, x, y-charYShift);
    }// END LEFTB
    
     //RIGHTA
      else if (state >0 && state <=1){
      PImage rightA;
     rightA = loadImage("Andromeda_Pos3x.png");//loadImage("righta.png");
     image(rightA, x,y-charYShift);
    }// END RIGHTA
    
    //RIGHTB
     else if (state >1 && state <=2){
     PImage rightB;
     rightB = loadImage("Andromeda_Pos4x.png");//loadImage("rightb.png");
     image(rightB, x, y-charYShift);
    }// END RIGHTB
    
    //STILL
    else if(state==0){
     PImage still;
     still = loadImage("Andromeda_Pos_1x.png");//loadImage("still.png"); Primera imagen
     image(still, x, y-charYShift);
    }//END STILL
    //Moviemiento especial
    if (state >3 && state <=4){
     PImage Jeza; //Almacenamos la imagen
     Jeza = loadImage("Mov3.png");//loadImage("lefta.png");
     image(Jeza, x, y-charYShift);
    }// END LEFTA
    
    //LEFTB
     else if (state >1 && state <=2 && key=='x'){ 
     PImage leftA;
     leftA = loadImage("Mov1.png");//loadImage("leftb.png");
     image(leftA, x, y-charYShift);
    }// END LEFTB


    
    
  }//END DISPLAY///////////////////
  

}//END CLASS///////////////////////
```

Para el jugador 2, se uso el mismo concepto que el jugador 1, sin embargo se hicieron unos pequeños cambios, tanto el los frames y movimientos del personaje.
```c
class Player2 {
  int x,y;
  float xSpeed,ySpeed;
  float accel,deccel;
  float maxXspd,maxYspd;
  float xSave,ySave;
  int xRep,yRep;
  float gravity;
  float state;
  float stateRate;
  float stateShift;
  int charXShift;
  int charYShift;
  int pace;
  
  Player2(int _x, int _y ) {
    x = _x;
    y = _y;
    xSpeed = 2;
    ySpeed = 2;
    accel = 0.5;
    deccel = 0.5;
    maxXspd = 2;
    maxYspd = 12;
    xSave = 0;
    ySave = 0;
    xRep = 0;
    yRep = 0;
    gravity = 0.3;
    stateRate = .1;
    stateShift = 2;
    charXShift = 22;
    charYShift = 42;
    pace = 2;
  }
  
  void update() {
    //Aqui ponemos lo que hará la imagen
    if ( (keyPressed==true)&&(key=='d') ) {
      xSpeed += accel;
      if ( xSpeed > maxXspd ) {
        xSpeed = maxXspd;
      }
      state = state + stateRate;
            if (state >2) {
            state =  stateRate;
           }
    }
    //MOV
    else if ( (keyPressed==true)&&(key=='a') ) {
      xSpeed -= accel;
      if ( xSpeed < -maxXspd ) {
        xSpeed = -maxXspd;
      }
      state = state - stateRate;
            if (state <-2) {
            state = - stateRate;
           }
    }
        //Movimiento especial
    else if ( (keyPressed==true)&&(key=='x') ) {
      //state=3;
      //cout<<state;
     // state=state;
     state =3;
      state = state + stateRate;
            if (state >6) {
           state =  stateRate;
           }
     }
    else { //neither right or left pressed, decelerate
      state = 0;
      if ( xSpeed > 0 ) {
        xSpeed -= deccel;
        if ( xSpeed < 0 ) {
           xSpeed = 0;
        }
      }
      if ( xSpeed < 0 ) {
        xSpeed += deccel;
        if ( xSpeed > 0 ) {
           xSpeed = 0;
        }
      }
    }
     
    if ( (keyPressed==true)&&(key=='w') ) {
      if ( !place_free(x,y+pace) && !place_free(x+charXShift,y+pace)) {
        ySpeed = -4.3;
      }
    }
    ySpeed += gravity;
    
    int signX = (xSpeed<0) ? -pace : pace;
    int signY = (ySpeed<0) ? -pace : pace;
                 println("signX is" + signX);
                 println("signY is" + signY);
        
    xRep += floor(abs(xSpeed));
    yRep += floor(abs(ySpeed));
                 println(xRep);
                 println("yRep is" + yRep);             
                 
    for ( ; yRep > 0; yRep-- ) {
      if ( place_free(x,y+signY) && place_free(x+charXShift,y+signY)) {
        y += signY;
      }
      else {
        ySpeed = 0;
      }
    }
    
    
    for ( ; xRep > 0; xRep-- ) {
      if ( place_free(x+signX,y-charYShift) && place_free(x+signX,y) ) {
        x += signX;
    if(x==580){
       x=0;
     }       
     if(x==-20){
       x=570;
     }
    }
    else{
      xSpeed = 0;
    }
  }
  }
  void display() {//DISPLAY///////////////
    
    //LEFTA
    if (state <0 && state >=-1){
     PImage leftB; //Almacenamos la imagen
     leftB = loadImage("Hyoga_pos1i.png");//loadImage("lefta.png");
     image(leftB, x, y-charYShift);
    }// END LEFTA
    
    //LEFTB
     else if (state <-1 && state >=-2){ 
     PImage leftB;
     leftB = loadImage("Hyoga_pos2i.png");//loadImage("leftb.png");
     image(leftB, x, y-charYShift);
    }// END LEFTB
    
     //RIGHTA
      else if (state >0 && state <=1){
      PImage rightA;
     rightA = loadImage("Hyoga_pos1d.png");//loadImage("righta.png");
     image(rightA, x,y-charYShift);
    }// END RIGHTA
    
    //RIGHTB
     else if (state >1 && state <=2){
     PImage rightB;
     rightB = loadImage("Hyoga_pos2d.png");//loadImage("rightb.png");
     image(rightB, x, y-charYShift);
    }// END RIGHTB
    
    //STILL
    else if(state==0){
     PImage still;
     still = loadImage("Hyoga_pos1.png");//loadImage("still.png"); Primera imagen
     image(still, x, y-charYShift);
    }//END STILL
    //Moviemiento especial
    if (state >3 && state <=4){
     PImage Jeza; //Almacenamos la imagen
     Jeza = loadImage("Hyoga_special.png");//loadImage("lefta.png");
     image(Jeza, x, y-charYShift);
    }// END LEFTA
    
    //LEFTB

    
    
  }//END DISPLAY///////////////////
  

}//END CLASS///////////////////////
```

El resultado grafico del juego se puede ver en la siguiente imagen, donde se aprecia a los 2 personajes sobre el un escenario de juego. 

![image](https://user-images.githubusercontent.com/100887194/158913324-5e6e3289-6dab-4200-9406-4a7711cf92b2.png)

Para ver el funcionamiento del juego, los movimientos de los personajes y el uso del acelerometro, puede hacer click en el siguiente enlace: [Video Demostrativo](https://www.youtube.com/watch?v=5emoO7hrtCA) 


Conclusión: Nos pareció un reto bastante interesante, pues nos permitió reflejar los conocimientos que adquirimos durante la unidad de formación, al mismo tiempo también reforzábamos dichos conocimientos. 
Mediante el desarrollo encontramos algunas dificultades, como lo fueron errores en la lógica de programación u otros como la lectura de los datos del sensor, sin embargo, con la ayuda de los docentes, logramos darle solución al reto de manera exitosa.

