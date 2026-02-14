# Myths-Unleashed-Chapter01
#define _CRT_SECURE_NO_WARNINGS
#include "iGraphics.h"
#include <stdio.h>
#include <stdlib.h>
#include <math.h>

// =================== SCREEN ===================
const int W = 1280;
const int H = 720;

// =================== ASSET PATH ===================
// IMPORTANT: Put HomePage.bmp here: Debug\Images\HomePage.bmp
const char* BG_HOME = "D:\\MythsUnleashed-Twilight Tournament of Immortals\\MythUnleashed-Chap01\\MythUnleashed-Chap01\\Debug\\Images\\HomePage.bmp";
// =================== MENU STATE ===================
int dropdownOpen = 0;
int hoverIndex = -1;

// MENU button (top-right)
int ddW = 180, ddH = 44;
int ddX = W - ddW - 30;
int ddY = H - ddH - 30;

// Dropdown items
const char* items[] = { "Start Game", "Load Game", "Settings", "Exit" };
const int itemCount = 4;
int itemH = 42;

// =================== UTILS ===================
int inRect(int mx, int my, int x, int y, int w, int h) {
	return (mx >= x && mx <= x + w && my >= y && my <= y + h);
}

// =================== ACTIONS ===================
void handleMenuClick(int idx) {
	if (idx == 0) {
		// TODO: go to next screen
		// e.g., gScreen = CHAPTER_SELECT;
		printf("Start Game clicked\n");
	}
	else if (idx == 1) {
		printf("Load Game clicked\n");
	}
	else if (idx == 2) {
		printf("Settings clicked\n");
	}
	else if (idx == 3) {
		exit(0);
	}
}

// =================== DRAW HELPERS ===================
void drawTitle() {
	// Shadow
	iSetColor(0, 0, 0);
	iText(W / 2 - 260 + 3, H - 120 - 3, "MYTHS UNLEASHED", GLUT_BITMAP_TIMES_ROMAN_24);

	// Main title
	iSetColor(255, 200, 40);
	iText(W / 2 - 260, H - 120, "MYTHS UNLEASHED", GLUT_BITMAP_TIMES_ROMAN_24);

	// Subtitle
	iSetColor(240, 240, 240);
	iText(W / 2 - 250, H - 155, "TWILIGHT TOURNAMENT OF IMMORTALS", GLUT_BITMAP_HELVETICA_18);

	// Hint
	iSetColor(220, 220, 220);
	iText(20, 20, "Press ESC to quit. Press M to toggle menu.", GLUT_BITMAP_HELVETICA_12);
}

void drawDropdown() {
	// MENU button
	iSetColor(20, 20, 25);
	iFilledRectangle(ddX, ddY, ddW, ddH);

	iSetColor(255, 140, 0);
	iRectangle(ddX, ddY, ddW, ddH);

	iSetColor(240, 240, 240);
	iText(ddX + 18, ddY + 14, "MENU", GLUT_BITMAP_HELVETICA_18);

	// down arrow
	iLine(ddX + ddW - 28, ddY + 26, ddX + ddW - 18, ddY + 26);
	iLine(ddX + ddW - 28, ddY + 26, ddX + ddW - 23, ddY + 18);
	iLine(ddX + ddW - 18, ddY + 26, ddX + ddW - 23, ddY + 18);

	if (!dropdownOpen) return;

	int listH = itemCount * itemH;
	int lx = ddX;
	int ly = ddY - listH;

	// list background
	iSetColor(10, 10, 12);
	iFilledRectangle(lx, ly, ddW, listH);

	iSetColor(255, 140, 0);
	iRectangle(lx, ly, ddW, listH);

	// items
	for (int i = 0; i < itemCount; i++) {
		int iy = ddY - (i + 1) * itemH;

		if (i == hoverIndex) {
			iSetColor(255, 140, 0);
			iFilledRectangle(lx + 2, iy + 2, ddW - 4, itemH - 4);

			iSetColor(0, 0, 0);
			iText(lx + 16, iy + 14, (char*)items[i], GLUT_BITMAP_HELVETICA_18);
		}
		else {
			iSetColor(230, 230, 230);
			iText(lx + 16, iy + 14, (char*)items[i], GLUT_BITMAP_HELVETICA_18);
		}

		// divider line
		iSetColor(60, 60, 60);
		iLine(lx + 8, iy, lx + ddW - 8, iy);
	}
}

void drawHome() {
	// Background image
	iShowBMP(0, 0, (char*)BG_HOME);

	// Overlay UI
	drawTitle();
	drawDropdown();
}

// =================== iGraphics CALLBACKS ===================
void iDraw() {
	iClear();
	drawHome();
}

void iMouseMove(int mx, int my) {}

void iPassiveMouseMove(int mx, int my) {
	hoverIndex = -1;
	if (!dropdownOpen) return;

	for (int i = 0; i < itemCount; i++) {
		int iy = ddY - (i + 1) * itemH;
		if (inRect(mx, my, ddX, iy, ddW, itemH)) {
			hoverIndex = i;
			break;
		}
	}
}

void iMouse(int button, int state, int mx, int my) {
	if (button == GLUT_LEFT_BUTTON && state == GLUT_DOWN) {
								
		// click MENU button
		if (inRect(mx, my, ddX, ddY, ddW, ddH)) {
			dropdownOpen = !dropdownOpen;
			return;
		}

		// click dropdown items
		if (dropdownOpen) {
			for (int i = 0; i < itemCount; i++) {
				int iy = ddY - (i + 1) * itemH;
				if (inRect(mx, my, ddX, iy, ddW, itemH)) {
					dropdownOpen = 0;
					handleMenuClick(i);
					return;
				}
			}
			// click outside closes
			dropdownOpen = 0;
		}
	}
}

void iKeyboard(unsigned char key) {
	if (key == 27) exit(0); // ESC

	if (key == 'm' || key == 'M') {
		dropdownOpen = !dropdownOpen;
	}
}
void fixedUpdate() {
	// update animations, timers, etc.
}

void iSpecialKeyboard(unsigned char key) {}




// =================== MAIN ===================
int main() {
	iInitialize(1280, 720, "Myths Unleashed - Twilight Tournament of Immortals");
	return 0;
}
