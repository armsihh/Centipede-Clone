// ARMISH TAUQIR
// CS - B
// 23I-0786
// CS Programming Fundamentals Final Project

#include <iostream>
#include <SFML/Graphics.hpp>
#include <SFML/Audio.hpp>

using namespace std;

// Initializing Dimensions.
// resolutionX and resolutionY determine the rendering resolution.
const int resolutionX = 960;
const int resolutionY = 960;
const int boxPixelsX = 32;
const int boxPixelsY = 32;
const int gameRows = resolutionX / boxPixelsX; 	// Total rows on grid
const int gameColumns = resolutionY / boxPixelsY; 	// Total columns on grid

//game control variables
const int numshrooms = (rand() % 11 ) + 20;	//number of mushrooms
float centipedeDelay = 100;			//speed of the centipede
static int score = 0;				//score

// Initializing GameGrid.
int gameGrid[gameRows][gameColumns] = {};

// The following exist purely for readability.
const int x = 0;
const int y = 1;
const int exists = 2;

// declaring all the functions, their purpose is mentioned at the definition

void drawPlayer (sf::RenderWindow& window, float player[], sf::Sprite& playerSprite);
void movePlayer (float player[], sf::Event& event);
bool playercollides (float centipede[][3], float player[], int length);

void moveBullet (float bullet[], sf::Clock& bulletClock, float shrooms[][3], sf::Sound& destroyed);
void drawBullet (sf::RenderWindow& window, float bullet[], sf::Sprite& bulletSprite);
bool bullethit (float centipede[][3], float bullet[], int& length, bool line[], sf::Sound& levelup);
bool bulletcollides (float shrooms[][3], float bullet[], sf::Sound& destroyed);

void drawShrooms (sf::RenderWindow& window, float shrooms[][3], sf::Sprite& mushroomSprite, sf::Sprite& halfhealthSprite);
void spawnShrooms (float shrooms[][3]);


void moveCentipede (float centipede[][3], int length, sf::Clock& centipedeClock, float shrooms[][3], bool line[], bool& goingdown);
void drawCentipede (sf::RenderWindow& window, float centipede[][3], int length, sf::Sprite& centipedeSprite, sf::Sprite& centipedeHead);
bool centipedeCollides (float shrooms[][3], float centipede[][3], int length, bool line[], int i);


int main()
{
	srand(time(0));

	// Declaring RenderWindow.
	sf::RenderWindow window(sf::VideoMode(resolutionX, resolutionY), "Centipede", sf::Style::Close | sf::Style::Titlebar);

	// Used to resize your window if it's too big or too small. Use according to your needs.
	window.setSize(sf::Vector2u(640, 640)); // Recommended for 1366x768 (768p) displays.
	// window.setSize(sf::Vector2u(1280, 1280)); // Recommended for 2560x1440 (1440p) displays.
	// window.setSize(sf::Vector2u(1920, 1920)); // Recommended for 3840x2160 (4k) displays.
	
	// Used to position your window on every launch. Use according to your needs.
	window.setPosition(sf::Vector2i(100, 0));
	
	//set the maximum framerate
	window.setFramerateLimit(240);

	// Initializing Background Music.
	sf::Music bgMusic;
	bgMusic.openFromFile("Music/field_of_hopes.ogg");
	bgMusic.play();
	bgMusic.setVolume(70);

	// Initializing Background.
	sf::Texture backgroundTexture;
	sf::Sprite backgroundSprite;
	backgroundTexture.loadFromFile("Textures/background.png");
	backgroundSprite.setTexture(backgroundTexture);
	backgroundSprite.setColor(sf::Color(255, 255, 255, 255 * 0.5)); 
	
	// Initializing Player and Player Sprites.
	float player[2] = {};
	player[x] = (gameColumns / 2) * boxPixelsX;
	player[y] = (gameColumns * 5 / 6) * boxPixelsY;
	sf::Texture playerTexture;
	sf::Sprite playerSprite;
	playerTexture.loadFromFile("Textures/player.png");
	playerSprite.setTexture(playerTexture);
	playerSprite.setTextureRect(sf::IntRect(0, 0, boxPixelsX, boxPixelsY));

	// Initializing Bullet and Bullet Sprites.
	float bullet[3] = {};
	bullet[x] = player[x];
	bullet[y] = player[y] - boxPixelsY;
	bullet[exists] = false;
	sf::Clock bulletClock;
	sf::Texture bulletTexture;
	sf::Sprite bulletSprite;
	bulletTexture.loadFromFile("Textures/bullet.png");
	bulletSprite.setTexture(bulletTexture);
	bulletSprite.setTextureRect(sf::IntRect(0, 0, boxPixelsX, boxPixelsY));
	sf::Clock playerClock;
	
	// Initializing Mushroom Sprites.
	sf::Texture mushroomTexture;
	sf::Sprite mushroomSprite;
	mushroomTexture.loadFromFile("Textures/shroom.png");
	mushroomSprite.setTexture(mushroomTexture);
	mushroomSprite.setTextureRect(sf::IntRect(0, 0, boxPixelsX, boxPixelsY));
	
	sf::Texture halfhealthTexture;
	sf::Sprite halfhealthSprite;
	halfhealthTexture.loadFromFile("Textures/halfshroom.png");
	halfhealthSprite.setTexture(halfhealthTexture);
	halfhealthSprite.setTextureRect(sf::IntRect(0, 0, boxPixelsX, boxPixelsY));

	// Initializing Mushrooms
	float shrooms[numshrooms][3];
	spawnShrooms(shrooms);
	
	// initiailizing centipede
	int startpos = rand() % (gameColumns * boxPixelsX);	//to start from a randome x position
	float centipede[12][3];
	for (int i = 0; i < 12; i++)
	{
		centipede[i][x] = startpos + (i*boxPixelsX) ;	// x
		centipede[i][y] = 0;				// y
		centipede[i][exists] = true ;		
	}
 	
 	// load centipede body texture
	sf::Clock centipedeClock;	//centipede clock
	sf::Texture centipedeTexture;
	sf::Sprite centipedeSprite;
	centipedeTexture.loadFromFile("Textures/c_body_left_walk.png");
	centipedeSprite.setTexture(centipedeTexture);
	centipedeSprite.setTextureRect(sf::IntRect(0, 0, boxPixelsX, boxPixelsY));

	// load centipede head texture
	sf::Texture centipedeheadTexture;
	sf::Sprite centipedeHead;
	centipedeheadTexture.loadFromFile("Textures/c_head_left_walk.png");
	centipedeHead.setTexture(centipedeheadTexture);
	centipedeHead.setTextureRect(sf::IntRect(0, 0, boxPixelsX, boxPixelsY));
	
	//length and direction of the centipede
	bool line[12] = {1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1};
	int length = 12;
	
	// to display the score
	sf::Font font;
	font.loadFromFile("Textures/font_roughencornerreg.ttf"); 
	sf::Text scoreText;
	scoreText.setFont(font);
	scoreText.setCharacterSize(42);
	scoreText.setFillColor(sf::Color::White);
	scoreText.setPosition(resolutionX - 200 , resolutionY - 70); 
	
	//load sound effects
	
	//death sound
	sf::SoundBuffer deathsound;
	deathsound.loadFromFile("Sound Effects/death.wav");
	sf::Sound death;
	death.setBuffer(deathsound);
	death.setVolume(60);
	
	// bullet fired sound
	sf::SoundBuffer firesound;
	firesound.loadFromFile("Sound Effects/fire1.wav");
	sf::Sound fire;
	fire.setBuffer(firesound);
	fire.setVolume(45);
	
	// level up sound
	sf::SoundBuffer up1;
	up1.loadFromFile("Sound Effects/1up.wav");
	sf::Sound levelup;
	levelup.setBuffer(up1);
	
	//kill sound
	sf::SoundBuffer kill;
	kill.loadFromFile("Sound Effects/kill.wav");
	sf::Sound destroyed;
	destroyed.setBuffer(kill);
	destroyed.setVolume(60);
	
	// game boolean variables
	bool deathplay = false ;	//used to play death sound once
	bool gameisover = false ;	//used to check if game is over
	bool goingdown = true ;	//used to check the centipedes current state (going up or down)
	
	while(window.isOpen()) 
	{
		// if the game is running
		if (!gameisover)
		{
			//initialize the background
			window.draw(backgroundSprite);
			scoreText.setString("Score: " + std::to_string(score));
			window.draw(scoreText);
			
			// draw the player, centipede, and mushrooms
			drawPlayer(window, player, playerSprite);
			moveCentipede(centipede, length, centipedeClock, shrooms, line, goingdown);
			drawCentipede(window, centipede, length, centipedeSprite, centipedeHead);
			drawShrooms(window, shrooms, mushroomSprite, halfhealthSprite);
			
			//restart the player clock
			sf::Time elapsed = playerClock.restart();

			//fire the bullet
			if (bullet[exists] == true) 
			{
				moveBullet(bullet, bulletClock, shrooms, destroyed);
				drawBullet(window, bullet, bulletSprite);
				
				//check if the bullet hits the centipede 
				bool hit = bullethit (centipede, bullet, length, line, levelup);
				if (hit)
				{
					bullet[exists] = false;
				}
			}

			sf::Event e;
			while (window.pollEvent(e)) 
			{
				//close the window
				if (e.type == sf::Event::Closed) 
				{
					return 0;
				}
				//check if the player has fired a bullet and only allow player to fire a bullet once the current one has left the screen	
				if (e.type == sf::Event::KeyPressed && e.key.code == sf::Keyboard::Space && !bullet[exists]) 
				
				{
					fire.play();
					bullet[exists] = true;
					bullet[y] = player[y];
					bullet[x]=player[x];
				}
				
				//move the player
				movePlayer(player, e);
						
			}
		}
		
		//check if the game is over (player has collided with the centipede)
		gameisover = playercollides(centipede, player, length);
        
		if (gameisover)
		{
			// to play the death sound effect only once
			if (!deathplay)
			{
				death.play();
				deathplay = true;
			}
			
			//load the gameover screen
			sf::Texture gameOverTexture;
			gameOverTexture.loadFromFile("Textures/gameover.png");
			sf::Sprite gameOverSprite(gameOverTexture);
			window.draw(gameOverSprite);
			//display the final score
			scoreText.setPosition(352, 663); 
			scoreText.setCharacterSize(60);
			scoreText.setString("Score: " + std::to_string(score));
			window.draw(scoreText);
			
			//exit the game
			sf::Event gameEvent;
			while (window.pollEvent(gameEvent)) 
			{
				//close the window
				if (gameEvent.type == sf::Event::Closed) 
				{
					return 0;
				}
			}
		}
			
		window.display();
		window.clear();
	}
}

//------------------------PLAYER FUNCTIONS--------------------

//draw the player
void drawPlayer(sf::RenderWindow& window, float player[], sf::Sprite& playerSprite) 
{
	playerSprite.setPosition(player[x], player[y]);
	window.draw(playerSprite);
}

//move the player
void movePlayer(float player[], sf::Event& e) 
{	
	// use the event key code to move the player
	if (e.type == sf::Event::KeyPressed) 
	{
		if (e.key.code == sf::Keyboard::W)
		{
			player[y] -= boxPixelsY;
		}
		if (e.key.code == sf::Keyboard::S)
		{
			player[y] += boxPixelsY;
		}
		if (e.key.code == sf::Keyboard::D)
		{
			player[x] += boxPixelsX;
		}
		if (e.key.code == sf::Keyboard::A)
		{
			player[x] -= boxPixelsX;
		}
		
		//making sure the player stays within bounds
		//the values are 32 pixels smaller than the actual screen because of sfml sprite pivoting
		player[y]= (player[y]>928)? 928 : ((player[y]<800)? 800: player[y]);	//y bounds
		player[x]= (player[x]>928)? 928 : ((player[x]<0)? 0: player[x]);	//x bounds
	}
	
}

//checks the players collision with the centipede
bool playercollides(float centipede[][3], float player[], int length)
{
	//set the collision initially to false
	bool collision = false;

	for (int i = 0; i < length; i++)
	{
		
		int centipedeX = centipede[i][x] ;
		int centipedeY = centipede[i][y] ;

		//check if the player is wihin the bounds of the centipede
		if (player[x] < centipedeX + boxPixelsX && player[x] + boxPixelsX > centipedeX &&
			player[y] < centipedeY + boxPixelsY && player[y] + boxPixelsY > centipedeY)
		{
			collision = true;	//return true if the player has collided with the centipede and end the game
			break;
		}
	}

    	return collision;
}

//------------------BULLET FUNCTIONS----------------------

//move the bullet
void moveBullet(float bullet[], sf::Clock& bulletClock, float shrooms[][3], sf::Sound& destroyed) 
{
	if (bulletClock.getElapsedTime().asMilliseconds() < 5)
		return;

	bulletClock.restart();
	bullet[y] -= 10;	
	if (bullet[y] < -64)
		bullet[exists] = false;
	
	//checking if the bullet collides with a mushroom
	bool collides = bulletcollides (shrooms, bullet, destroyed);
	
	if (collides)
	{
		bullet[exists] = false;
		return;	
	}
	
	
		
}

//draw the bullet
void drawBullet(sf::RenderWindow& window, float bullet[], sf::Sprite& bulletSprite) 
{
	bulletSprite.setPosition(bullet[x], bullet[y]);
	window.draw(bulletSprite);
}

//checks collision of bullet with shrooms
bool bulletcollides(float shrooms[][3], float bullet[], sf::Sound& destroyed)
{
	//set the collision originally to false
	bool collision = false;

	// as shrooms are declared in terms of game rows and cols, we convert bullet into terms of boxpixels so we can compare
	int bulletRow = bullet[y] / boxPixelsY;
	int bulletCol = bullet[x] / boxPixelsX;

	for (int i = 0; i < numshrooms; i++)
	{
	
		if ((bulletRow == shrooms[i][y]) && (bulletCol == shrooms[i][x] ) && (shrooms[i][exists]))
		{
			collision = true;
		    
			//manage the mushrooms' health
			shrooms[i][exists] -= 0.5 ;	//it takes two shots to destroy a mushroom
			
			if (shrooms[i][exists]<0)	//in case an error occurs and health goes below 0
				shrooms[i][exists]=0;
			    	
			if (shrooms[i][exists]==0)
			{
				destroyed.play();
			  	score++;	//add 1 to the score
		  	}
		  	
		 	break;
		}
	}

	return collision;
}

//checks the bullets collision with the centipede
bool bullethit(float centipede[][3], float bullet[], int& length, bool line[], sf::Sound& levelup)
{
	//set the collision to false initially
	bool hit = false;
	
	// setting the bullets radius to half a boxpixel, can also use full boxpixel but it will not be as accurate as we are using range-based collision
	float bulletRadius = boxPixelsX / 2; 

	for (int i = 0; i < length; i++)
	{
		float centipedeX = centipede[i][x];
		float centipedeY = centipede[i][y];

		//check if the bullet is within the centipedes hitbox
		if ((bullet[x] > centipedeX - bulletRadius) && (bullet[x] < centipedeX + boxPixelsX + bulletRadius) &&
		    (bullet[y] > centipedeY - bulletRadius) && (bullet[y] < centipedeY + boxPixelsY + bulletRadius))
		{
			hit = true;
		    
			if (i==0 || length == 0)	//if the head is hit, or if the length is 0
		    	{
		    		score += 20;			//add 20 to the score (headshot)
		    		levelup.play();		//play levelup sound effect
		    		centipedeDelay /= 2;		//increase the centipedes speed by a factor of 2
		    		length = 12;			//reset the centipedes length
		    		
		    		//re-initialize the centipede from the top of the screen
		    		int startpos = rand() % (gameColumns * boxPixelsX);			
				for (int j = 0; j < 12; j++)
				{
					
					centipede[j][x] = startpos + (j*boxPixelsX) ;	// x
					centipede[j][y] = 0;				// y
					centipede[j][exists] = true ;
					line[j] = 1;					//make the centipede move to the left
				}
					    		
		    	}
		    	
		    	else
		    	{
		    		score += 10;	// add 10 to the score (body hit)
		    		length--;	//decrease length
		    	}
		    		
			break;
		}
	}

    return hit;
}

//---------------MUSHROOM FUNCTIONS----------------------

//initializes the mushrooms
void spawnShrooms(float shrooms[][3]) 
{	
	//randomly spawn mushrooms
	for (int i = 0; i < numshrooms; ++i) 
	{
		shrooms [i][x] = rand() % gameColumns; //x coord
		shrooms[i][y] = (rand() % (gameRows-6)) + 1; //y coord
		shrooms[i][exists] = true ;
	}
}

//draws the mushrooms
void drawShrooms(sf::RenderWindow& window, float shrooms[][3], sf::Sprite& mushroomSprite, sf::Sprite& halfhealthSprite) 
{
	for (int i = 0; i < numshrooms; ++i) 
	{
		//mushrooms need to exist to be drawn
		if (shrooms[i][exists] == 1)
		{
			mushroomSprite.setPosition(shrooms[i][0] * boxPixelsX, shrooms[i][1] * boxPixelsY);
			window.draw(mushroomSprite);
		}
		
		//0.5 means the mushroom is half destroyed
		else if (shrooms[i][exists] == 0.5)
		{
			halfhealthSprite.setPosition(shrooms[i][0] * boxPixelsX, shrooms[i][1] * boxPixelsY);
			window.draw(halfhealthSprite);
		}
	}
}

//----------------CENTIPEDE FUNCTIONS--------------------

//moves the centipede accross the screen and within the player area
void moveCentipede(float centipede[][3], int length, sf::Clock& centipedeClock, float shrooms[][3], bool line[], bool& goingdown)
{
	if (centipedeClock.getElapsedTime().asMilliseconds() < centipedeDelay)
		return;

	//restart the centipede clock
	centipedeClock.restart();

	//move each segment
	for (int i = 0; i < length; i++)
	{
    		//check if the centipede collides with a mushroom
		bool collides = centipedeCollides(shrooms, centipede, length, line, i);
		if (collides)
		{
		    centipede[i][y] += boxPixelsY;	// move down one row 
		    line[i] = !line[i];	// reverse direction
		}
		
		// if the centipede is going down
        	if (goingdown)
        	{
			if (line[i])	//moving to the left
			{
				centipede[i][x] -= 16;

				if (centipede[i][x] < 0)	//reaches the leftmost side of the screen
				{
					centipede[i][x] = 0;
					centipede[i][y] += boxPixelsY;	//move down one row
					line[i] = false;			//reverse direction
				}	
			}
			else	//moving to the right
			{
				centipede[i][x] += 16;

				if (centipede[i][x] > 928)	//reaches the rightmost side of the screen
				{
					centipede[i][x] = 928;
					centipede[i][y] += boxPixelsY;	//move down one row
					line[i] = true;			//reverse direction
				}
			}
			
			//check if the centipede is at the bottom of the screen
			if ( centipede[i][y] > 928 )
			{
				goingdown = false ;			//start moving up
				centipede[i][y] = 928;			
				centipede[i][y] -= boxPixelsY;	//move up one row
			}
		}
		
		// if the centipede is going up
		else
		{
			if (line[i])	//moving to left
			{
				centipede[i][x] -= 16;

				if (centipede[i][x] < 0)	//reaches the leftmost side of the screen
				{
					centipede[i][x] = 0;			
					centipede[i][y] -= boxPixelsY ;	//move down one row
					line[i] = false;			//reverse direction
				}
			}
			else		//moving to right
			{
				centipede[i][x] += 16;

				if (centipede[i][x] > 928)	//reaches the rightmost side of the screen
				{
					centipede[i][x] = 928;
					centipede[i][y] -= boxPixelsY;	//move down one row
					line[i] = true;			//reverse direction
				}
				
			}
			
			//check if the centipede is at the top of player area
			if ( centipede[i][y] < 800)
			{
				goingdown = true;			//start moving down again
				centipede[i][y] = 800;
				centipede[i][y] += boxPixelsY ;	//move down one row
			}
		}
	}
}

//draws the centipede
void drawCentipede(sf::RenderWindow& window, float centipede[][3], int length, sf::Sprite& centipedeSprite, sf::Sprite& centipedeHead) 
{
	for (int i=0; i<length; i++)
	{	
		if (centipede[i][exists])
		{
			//draw head
			if (i==0)
			{
				centipedeHead.setPosition(centipede[i][x], centipede[i][y]);
				window.draw(centipedeHead);
			}
			
			//draw body
			else 
			{
				centipedeSprite.setPosition(centipede[i][x], centipede[i][y]);
				window.draw(centipedeSprite);
			}
		}
	}
}

//checks if the centipede and mushrooms collide
bool centipedeCollides ( float shrooms[][3], float centipede[][3], int length,  bool line[], int i)
{
	//set collision initially to false
	bool collision = false ;
	
	for (int j = 0; j < numshrooms; j++)
	{
				
		int centipedeY = centipede[i][y];// / boxPixelsY;
		int centipedeX = centipede[i][x] ;/// boxPixelsX;		
		
		//check if the centipede is within a mushroom's range
		if (centipedeX < ((shrooms[j][x]*boxPixelsX) + boxPixelsX) && centipedeX + boxPixelsX > shrooms[j][x] * boxPixelsX &&
			centipedeY < ((shrooms[j][y] * boxPixelsY) + boxPixelsY) && centipedeY + boxPixelsY > shrooms[j][y] * boxPixelsY && shrooms[j][exists])
		{			
			collision = true ;
			break;
		}
	}
	
	return collision;
}




