#include <stdio.h>
#include <stdlib.h>
#include <conio.h>
#include <windows.h>
#include <time.h>

#define LARGURA 70
#define ALTURA 24

// Estruturas
typedef struct {
    int x, y, antigo_x, antigo_y;
    int vidas;
    int oxigenio;
    int score;
    int mergulhadores;
    int dir; 
} Player;

typedef struct {
    int x, y, antigo_x, antigo_y;
    int vivo;
    int tipo; // 0=tubarão, 1=submarino inimigo, 2=barco da superfície
    int dir;  
} Enemy;

typedef struct {
    int x, y, antigo_x, antigo_y;
    int ativo;
    int dir;
} Torpedo;

typedef struct {
    int x, y, antigo_x, antigo_y;
    int ativo;
    int dir;
} Diver;

// Globais
Player player;
Enemy enemies[6]; 
Torpedo torpedo;
Torpedo enemy_torpedo;
Diver divers[3];

void gotoxy(int x, int y) {
    COORD coord;
    coord.X = x;
    coord.Y = y;
    SetConsoleCursorPosition(GetStdHandle(STD_OUTPUT_HANDLE), coord);
}

void setCor(int texto, int fundo) {
    SetConsoleTextAttribute(GetStdHandle(STD_OUTPUT_HANDLE), (WORD)(texto | (fundo << 4)));
}

void esconderCursor() {
    HANDLE out = GetStdHandle(STD_OUTPUT_HANDLE);
    CONSOLE_CURSOR_INFO cursorInfo;
    GetConsoleCursorInfo(out, &cursorInfo);
    cursorInfo.bVisible = FALSE;
    SetConsoleCursorInfo(out, &cursorInfo);
}

void ajustarJanela() {
    HANDLE hConsole = GetStdHandle(STD_OUTPUT_HANDLE);
    COORD bufferSize = {LARGURA + 2, ALTURA + 2};
    SetConsoleScreenBufferSize(hConsole, bufferSize);
    SMALL_RECT windowSize = {0, 0, LARGURA - 1, ALTURA - 1};
    SetConsoleWindowInfo(hConsole, TRUE, &windowSize);
}

// ==========================================
// TELA INICIAL (START SCREEN)
// ==========================================
void telaInicial() {
    int pisca = 0;
    while (1) {
        gotoxy(0, 0);
        // Fundo preto completo para o menu
        for (int y = 0; y < ALTURA; y++) {
            for (int x = 0; x < LARGURA; x++) printf(" ");
            printf("\n");
        }

        // Título estilizado em ASCII
        gotoxy(LARGURA / 2 - 17, 4);
        setCor(11, 0); // Ciano
        printf("██████╗ ███████╗ █████╗  ██████╗ ");
        gotoxy(LARGURA / 2 - 17, 5);
        printf("██╔════╝ ██╔════╝██╔══██╗██╔═══██╗");
        gotoxy(LARGURA / 2 - 17, 6);
        printf("███████╗ █████╗  ███████║██║   ██║");
        gotoxy(LARGURA / 2 - 17, 7);
        printf("╚════██║ ██╔══╝  ██╔══██║██║▄▄ ██║");
        gotoxy(LARGURA / 2 - 17, 8);
        printf("███████║ ███████╗██║  ██║╚██████╔╝");
        gotoxy(LARGURA / 2 - 17, 9);
        printf("╚══════╝ ╚══════╝╚═╝  ╚═╝ ╚══▀▀═╝ ");

        gotoxy(LARGURA / 2 - 17, 10);
        setCor(14, 0); // Amarelo
        printf("  ██████╗ ██╗   ██╗███████╗███████╗████████╗");
        gotoxy(LARGURA / 2 - 17, 11);
        printf(" ██╔═══██╗██║   ██║██╔════╝██╔════╝╚══██╔══╝");
        gotoxy(LARGURA / 2 - 17, 12);
        printf(" ██║   ██║██║   ██║█████╗  ███████╗   ██║   ");
        gotoxy(LARGURA / 2 - 17, 13);
        printf(" ██║▄▄ ██║██║   ██║██╔══╝  ╚════██║   ██║   ");
        gotoxy(LARGURA / 2 - 17, 14);
        printf(" ╚██████╔╝╚██████╔╝███████╗███████║   ██║   ");
        gotoxy(LARGURA / 2 - 17, 15);
        printf("  ╚══▀▀═╝  ╚═════╝ ╚══════╝╚══════╝   ╚═╝   ");

        // Texto de Start piscando
        gotoxy(LARGURA / 2 - 13, 18);
        if (pisca % 2 == 0) {
            setCor(15, 0); // Branco
            printf("PRESSIONE ESPACO PARA INICIAR");
        } else {
            printf("                             ");
        }

        gotoxy(LARGURA / 2 - 12, 21);
        setCor(8, 0); // Cinza
        printf("ATARI 2600 REMAKE - 2026");

        if (_kbhit()) {
            char t = (char)_getch();
            if (t == ' ') break;
        }

        pisca++;
        Sleep(250);
    }
    system("cls");
}

void inicializar() {
    player.x = LARGURA / 2 - 5;
    player.y = ALTURA / 2;
    player.antigo_x = player.x;
    player.antigo_y = player.y;
    player.oxigenio = 100;
    player.score = 0;
    player.mergulhadores = 0;
    player.dir = 1;
    player.vidas = 3;

    torpedo.ativo = 0;
    enemy_torpedo.ativo = 0;

    // Linha 0 (y=3) reservada para o Barco da Superfície
    enemies[0].y = 3;
    enemies[0].dir = 1;
    enemies[0].x = 2;
    enemies[0].tipo = 2; // Barco
    enemies[0].vivo = 1;

    // Outros inimigos (Tubarões e Submarinos) nas profundezas
    for (int i = 1; i < 6; i++) {
        enemies[i].y = 3 + (i * 3);
        enemies[i].dir = (i % 2 == 0) ? 1 : -1;
        enemies[i].x = (enemies[i].dir == 1) ? 2 : LARGURA - 10;
        enemies[i].tipo = (i % 2 == 0) ? 0 : 1;
        enemies[i].vivo = 1;
    }

    for (int i = 0; i < 3; i++) {
        divers[i].x = rand() % (LARGURA - 15) + 5;
        divers[i].y = ALTURA - 3;
        divers[i].dir = (i % 2 == 0) ? 1 : -1;
        divers[i].ativo = 1;
    }
}

// Desenha a estrutura do cenário fixa
void desenharCenarioFixo() {
    // 1. Placar Superior (Fundo Preto)
    for (int y = 0; y < 2; y++) {
        gotoxy(0, y);
        setCor(0, 0);
        for (int x = 0; x < LARGURA; x++) printf(" ");
    }

    // 2. Linha da Superfície Amarela/Branca
    gotoxy(0, 2);
    setCor(14, 14); 
    for (int x = 0; x < LARGURA; x++) printf("=");

    // 3. Bloco do Oceano Inteiro Azul
    for (int y = 3; y < ALTURA - 2; y++) {
        gotoxy(0, y);
        setCor(1, 1); 
        printf("|");
        for (int x = 1; x < LARGURA - 1; x++) printf(" ");
        printf("|");
    }

    // 4. Painel Inferior (Preto para os medidores)
    for (int y = ALTURA - 2; y < ALTURA; y++) {
        gotoxy(0, y);
        setCor(0, 0);
        for (int x = 0; x < LARGURA; x++) printf(" ");
    }
}

void renderizarHUD() {
    gotoxy(2, 0); setCor(15, 0);
    printf("SCORE: %06d", player.score);
    gotoxy(30, 0);
    printf("LIVES: %d", player.vidas);

    gotoxy(2, ALTURA - 2); setCor(14, 0); 
    printf("AIR: [");
    if (player.oxigenio > 35) setCor(10, 0); else setCor(12, 0); 
    for (int i = 0; i < 20; i++) {
        if (i < player.oxigenio / 5) printf("=");
        else printf(" ");
    }
    setCor(14, 0); printf("]");

    gotoxy(40, ALTURA - 2); setCor(11, 0);
    printf("DIVERS RESCUED: %d/6", player.mergulhadores);
}

void desenharSprites() {
    // Apaga posições antigas com fundo azul
    gotoxy(enemies[0].antigo_x, enemies[0].antigo_y);
    setCor(1, 1); printf("       ");

    gotoxy(player.antigo_x, player.antigo_y); printf("          ");

    for (int i = 1; i < 6; i++) {
        gotoxy(enemies[i].antigo_x, enemies[i].antigo_y);
        printf("       ");
    }

    for (int i = 0; i < 3; i++) {
        gotoxy(divers[i].antigo_x, divers[i].antigo_y);
        printf("   ");
    }

    if (torpedo.antigo_x > 0) { gotoxy(torpedo.antigo_x, torpedo.antigo_y); printf(" "); }
    if (enemy_torpedo.antigo_x > 0) { gotoxy(enemy_torpedo.antigo_x, enemy_torpedo.antigo_y); printf(" "); }

    // Desenha nas novas posições
    if (enemies[0].vivo) {
        gotoxy(enemies[0].x, enemies[0].y);
        setCor(15, 1); 
        printf("___|'|_");
        enemies[0].antigo_x = enemies[0].x;
        enemies[0].antigo_y = enemies[0].y;
    }

    setCor(10, 1); 
    for (int i = 0; i < 3; i++) {
        if (divers[i].ativo) {
            gotoxy(divers[i].x, divers[i].y);
            printf("[D]");
            divers[i].antigo_x = divers[i].x;
            divers[i].antigo_y = divers[i].y;
        }
    }

    for (int i = 1; i < 6; i++) {
        if (!enemies[i].vivo) continue;
        gotoxy(enemies[i].x, enemies[i].y);
        if (enemies[i].tipo == 0) {
            setCor(12, 1); 
            printf(enemies[i].dir == 1 ? "><(((o>" : "<o)))><");
        } else {
            setCor(13, 1); 
            printf("<###>");
        }
        enemies[i].antigo_x = enemies[i].x;
        enemies[i].antigo_y = enemies[i].y;
    }

    if (torpedo.ativo) {
        gotoxy(torpedo.x, torpedo.y);
        setCor(14, 1); 
        printf("-");
        torpedo.antigo_x = torpedo.x;
        torpedo.antigo_y = torpedo.y;
    } else { torpedo.antigo_x = 0; }

    if (enemy_torpedo.ativo) {
        gotoxy(enemy_torpedo.x, enemy_torpedo.y);
        setCor(12, 1); 
        printf("*");
        enemy_torpedo.antigo_x = enemy_torpedo.x;
        enemy_torpedo.antigo_y = enemy_torpedo.y;
    } else { enemy_torpedo.antigo_x = 0; }

    gotoxy(player.x, player.y);
    setCor(14, 1); 
    if (player.dir == 1) printf("----U---->");
    else printf("<----U----");
    player.antigo_x = player.x;
    player.antigo_y = player.y;
}

void entrada() {
    if (_kbhit()) {
        char tecla = (char)_getch();
        switch (tecla) {
            case 'w': case 'W': if (player.y > 3) player.y--; break; 
            case 's': case 'S': if (player.y < ALTURA - 4) player.y++; break;
            case 'a': case 'A': if (player.x > 2) player.x -= 2; player.dir = -1; break;
            case 'd': case 'D': if (player.x < LARGURA - 11) player.x += 2; player.dir = 1; break;
            case ' ': 
                if (!torpedo.ativo) {
                    torpedo.ativo = 1;
                    torpedo.dir = player.dir;
                    torpedo.x = (player.dir == 1) ? player.x + 10 : player.x - 1;
                    torpedo.y = player.y;
                }
                break;
        }
    }
}

void logica() {
    static int frames = 0;
    frames++;

    for (int i = 0; i < 6; i++) {
        if (frames % 3 == 0 && enemies[i].vivo) {
            enemies[i].x += enemies[i].dir;
            if (enemies[i].x <= 1 || enemies[i].x >= LARGURA - 9) {
                enemies[i].dir *= -1;
            }
        }

        if (enemies[i].tipo == 1 && enemies[i].vivo && !enemy_torpedo.ativo && (rand() % 140 == i)) {
            enemy_torpedo.ativo = 1;
            enemy_torpedo.x = enemies[i].x + (enemies[i].dir == 1 ? 6 : -1);
            enemy_torpedo.y = enemies[i].y;
            enemy_torpedo.dir = enemies[i].dir;
        }
    }

    if (frames % 5 == 0) {
        for (int i = 0; i < 3; i++) {
            if (divers[i].ativo) { // Corrigido de .active para .ativo
                divers[i].x += divers[i].dir;
                if (divers[i].x <= 2 || divers[i].x >= LARGURA - 5) divers[i].dir *= -1;
            }
        }
    }

    if (torpedo.ativo) {
        torpedo.x += (torpedo.dir * 2);
        if (torpedo.x <= 1 || torpedo.x >= LARGURA - 2) torpedo.ativo = 0;
    }
    if (enemy_torpedo.ativo) {
        enemy_torpedo.x += enemy_torpedo.dir;
        if (enemy_torpedo.x <= 1 || enemy_torpedo.x >= LARGURA - 2) enemy_torpedo.ativo = 0;
    }

    if (player.y == 3) { 
        if (player.oxigenio < 100) player.oxigenio += 20;
        if (player.oxigenio > 100) player.oxigenio = 100;

        if (player.mergulhadores > 0) {
            if (player.mergulhadores == 6) player.score += 500; 
            player.score += player.mergulhadores * 50;
            player.mergulhadores = 0;
        }
    } else {
        if (frames % 10 == 0) player.oxigenio--;
    }

    if (player.oxigenio <= 0) {
        player.vidas--;
        player.oxigenio = 100;
        player.y = 3;
    }

    if (torpedo.ativo) {
        for (int i = 0; i < 6; i++) {
            if (enemies[i].vivo && torpedo.y == enemies[i].y && abs(torpedo.x - enemies[i].x) <= 4) {
                enemies[i].vivo = 0;
                torpedo.ativo = 0;
                player.score += (enemies[i].tipo == 0) ? 10 : (enemies[i].tipo == 1 ? 25 : 30);
                enemies[i].x = (enemies[i].dir == 1) ? 2 : LARGURA - 10;
                enemies[i].vivo = 1;
            }
        }
    }

    for (int i = 0; i < 6; i++) {
        if (enemies[i].vivo && enemies[i].y == player.y && abs(enemies[i].x - player.x) <= 6) {
            player.vidas--; player.y = 3;
        }
    }

    if (enemy_torpedo.ativo && enemy_torpedo.y == player.y && enemy_torpedo.x >= player.x && enemy_torpedo.x <= player.x + 10) {
        enemy_torpedo.ativo = 0; player.vidas--; player.y = 3;
    }

    for (int i = 0; i < 3; i++) {
        if (divers[i].ativo && player.y == divers[i].y && abs(player.x - divers[i].x) <= 6) {
            if (player.mergulhadores < 6) {
                player.mergulhadores++;
                divers[i].x = rand() % (LARGURA - 15) + 5;
            }
        }
    }
}

int main() {
    srand((unsigned int)time(NULL));
    ajustarJanela();
    esconderCursor();
    
    telaInicial(); 
    inicializar();
    desenharCenarioFixo(); 

    while (player.vidas > 0) {
        renderizarHUD();
        desenharSprites();
        entrada();
        logica();
        Sleep(30); 
    }

    setCor(7, 0);
    system("cls");
    setCor(12, 0);
    printf("\n\n\n\t=================================\n");
    printf("\t            GAME OVER            \n");
    printf("\t=================================\n");
    setCor(15, 0);
    printf("\t PONTUACAO FINAL: %d pontos\n\n", player.score);
    system("pause");

    return 0;
}
