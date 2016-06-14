# 心情旅行車
### Objective
 以顏色辨識代替色光辨識，隨著Webcam鏡頭出現的顏色不同，播放音樂及移動 

### List of software or hardware components
 **software** 
 1. OpenCV 
 2. SimpleIDE 

**hardware** 
 1. Boe-Bot Robot 
 2. Webcam 
 3. Nitrogen6x 
 
### About my Final Project
* **Reviews**
 
 首先做完Lab12的QT部分，利用QT，一整合圖形及C Code等語言功能的平台，結合網路上的顏色辨識Source Code來辨識顏色。在這次的Final Project裡，原本要做三種顏色的辨識，但不知為何調了各種顏色的參數後只要辨識到紅色，藍色也會跟著觸動辨識，因此後來DEMO時放棄紅色部分，原因可能為原本紅色的亮度飽和度等出現在相機上後就完全不同所導致。

* **Code in QT**
 #include "mainWindow.h"
 #include <QApplication>
 #include "xbee.h"

 /*int main(int argc, char *argv[])
 {
    QApplication a(argc, argv);
    mainWindow w(0);
    w.show();
    
    return a.exec();
 }
 */




 #include <iostream>
 #include "opencv2/highgui/highgui.hpp"
 #include "opencv2/imgproc/imgproc.hpp"

 using namespace cv;
 using namespace std;

 int main( int argc, char** argv )
 {
    VideoCapture cap(0); //capture the video from webcam

    if ( !cap.isOpened() )  // if not success, exit program
    {
         cout << "Cannot open the web cam" << endl;
         return -1;
    }

    //namedWindow("Control", CV_WINDOW_AUTOSIZE); //create a window called "Control"

 int iLowH = 170;
 int iHighH = 179;

 int iLowS = 150;
 int iHighS = 255;

 int iLowV = 60;
 int iHighV = 255;

 int iLowH1 = 100;
 int iHighH1 = 179;

 int iLowS1 = 150;
 int iHighS1 = 255;

 int iLowV1 = 60;
 int iHighV1 = 255;

 int iLowH2 = 50;
 int iHighH2 = 179;

 int iLowS2 = 150;
 int iHighS2 = 255;

 int iLowV2 = 60;
 int iHighV2 = 255;


 Xbee *xbee;

 /*//Create trackbars in "Control" window
 createTrackbar("LowH", "Control", &iLowH, 179); //Hue (0 - 179)
 createTrackbar("HighH", "Control", &iHighH, 179);

 createTrackbar("LowS", "Control", &iLowS, 255); //Saturation (0 - 255)
 createTrackbar("HighS", "Control", &iHighS, 255);

 createTrackbar("LowV", "Control", &iLowV, 255);//Value (0 - 255)
 createTrackbar("HighV", "Control", &iHighV, 255);
*/
 /*int iLastX = -1;
 int iLastY = -1;
*/

 //Capture a temporary image from the camera
 Mat imgTmp;
 cap.read(imgTmp);

 //Create a black image with the size as the camera output
 Mat imgLines = Mat::zeros( imgTmp.size(), CV_8UC3 );;


 while (true)
 {
  Mat imgOriginal;
  Mat imgOriginal1;
  Mat imgOriginal2;

  bool bSuccess = cap.read(imgOriginal); // read a new frame from video
  bool bSuccess1 = cap.read(imgOriginal1); // read a new frame from video
  bool bSuccess2 = cap.read(imgOriginal2); // read a new frame from video



  if (!bSuccess) //if not success, break loop
  {
      cout << "Cannot read a frame from video stream" << endl;
      break;
  }
  if (!bSuccess1) //if not success, break loop
  {
      cout << "Cannot read a frame from video stream" << endl;
      break;
  }
  if (!bSuccess2) //if not success, break loop
  {
      cout << "Cannot read a frame from video stream" << endl;
      break;
  }

  Mat imgHSV;
  Mat imgHSV1;
  Mat imgHSV2;

  cvtColor(imgOriginal, imgHSV, COLOR_BGR2HSV); //Convert the captured frame from BGR to HSV
  cvtColor(imgOriginal1, imgHSV1, COLOR_BGR2HSV); //Convert the captured frame from BGR to HSV
  cvtColor(imgOriginal2, imgHSV2, COLOR_BGR2HSV); //Convert the captured frame from BGR to HSV

  Mat imgThresholded;
  Mat imgThresholded1;
  Mat imgThresholded2;

  inRange(imgHSV, Scalar(iLowH, iLowS, iLowV), Scalar(iHighH, iHighS, iHighV), imgThresholded); //Threshold the image
  inRange(imgHSV1, Scalar(iLowH1, iLowS1, iLowV1), Scalar(iHighH1, iHighS1, iHighV1), imgThresholded1); //Threshold the image
  inRange(imgHSV2, Scalar(iLowH2, iLowS2, iLowV2), Scalar(iHighH2, iHighS2, iHighV2), imgThresholded2); //Threshold the image

  /*//morphological opening (removes small objects from the foreground)
  erode(imgThresholded, imgThresholded, getStructuringElement(MORPH_ELLIPSE, Size(5, 5)) );
  dilate( imgThresholded, imgThresholded, getStructuringElement(MORPH_ELLIPSE, Size(5, 5)) );

  //morphological closing (removes small holes from the foreground)
  dilate( imgThresholded, imgThresholded, getStructuringElement(MORPH_ELLIPSE, Size(5, 5)) );
  erode(imgThresholded, imgThresholded, getStructuringElement(MORPH_ELLIPSE, Size(5, 5)) );
  */

  //Calculate the moments of the thresholded image
  Moments oMoments = moments(imgThresholded);
  Moments oMoments1 = moments(imgThresholded1);
  Moments oMoments2 = moments(imgThresholded2);

  double dArea = oMoments.m00;
  double dArea1 = oMoments1.m00;
  double dArea2 = oMoments2.m00;

  // if the area <= 10000, I consider that the there are no object in the image and it's because of the noise, the area is not zero
  if (dArea > 10000)
  {


   xbee = new Xbee("/dev/ttyUSB0");
   xbee->setDir('f');
   xbee->start();
   /*//calculate the position of the ball
   int posX = dM10 / dArea;
   int posY = dM01 / dArea;

   iLastX = posX;
   iLastY = posY;*/
  }

  if (dArea1 > 10000000)
  {


   xbee = new Xbee("/dev/ttyUSB0");
   xbee->setDir('b');
   xbee->start();

  }

  if (dArea2 > 10000000)
  {


   xbee = new Xbee("/dev/ttyUSB0");
   xbee->setDir('1');
   xbee->start();

  }

  //imshow("Thresholded Image", imgThresholded); //show the thresholded image

  imshow("Original", imgOriginal); //show the original image

        if (waitKey(30) == 27) //wait for 'esc' key press for 30ms. If 'esc' key is pressed, break loop
       {
            cout << "esc key is pressed by user" << endl;
            break;
       }
    }

   return 0;
}

* **Code in SimpleIDE**
 #include "simpletools.h"
 #include "servo.h"
 #include "fdserial.h"
 #include "wavplayer.h"
 #include "servodiffdrive.h"
 #include "ping.h"                             // Include ping header

 #define PIN_SOUND       26 // pin for the speaker, default=26
 #define PIN_XBEE_RX      0
 #define PIN_XBEE_TX      1
 #define PIN_SERVO_LEFT  14
 #define PIN_SERVO_RIGHT 15
 #define PIN_SERVO_MID 16

 volatile int ch;
 volatile int XeeChange=0;
 volatile int cmDist=0;
 volatile int turn=0;
 volatile unsigned int lockR;            // Lock ID 
 int DO = 22, CLK = 23, DI = 24, CS = 25;        // SD I/O pins
 int * cog_ptr[8];
 const char *WAVfile[] = {"jagger.wav","somebody.wav","callme.wav","rolling.wav","origin.wav","techloop.wav"};       // Set up techloop string
 int degree[] = {1080,1260,1440,1620,1800,
                1620,1440,1260,1080,900,
                720,540,360,180,0,
                180,360,540,720,900};
 int degreeindex=0;
 int pinLeft, pinRight, rampLeft, rampRight;   // Variables shared by functions
 volatile fdserial *xbee;

 void XBee();
 void music(int ch);
 void robot();
 void PING();
 char char2lowercase (char c);

 int main (void) {
  xbee = fdserial_open(PIN_XBEE_RX, PIN_XBEE_TX, 0, 9600);
  sd_mount(DO, CLK, DI, CS);                      // Mount SD card
  drive_pins(PIN_SERVO_LEFT, PIN_SERVO_RIGHT);    // Set the Left and Right servos
  print("=================================\n");
  print("  Propeller Boe-Bot Audio Player \n");
  print("=================================\n\n");
  print("[1] Move like jagger\n");
  print("[2] Somebody that I used to know\n");
  print("[3] Call me maybe\n");
  print("[4] Rolling in the deep\n");
  print("[5] Origin\n");
  print("[6] Techloop\n\n");
  
  print("[X] Stop playback\n");
  print("[S] Stop robot\n");
  print("[R] Start robot\n");
  
  cog_ptr[1] = cog_run(&XBee,32);
  
  while(1)
  {
    if(XeeChange)
    {
      ch = char2lowercase(ch);
      switch ((char) ch)
      {
        case '1':
        case '2':
        case '3':
        case '4':
        case '5':
        case '6':
          music(ch);
          print("Let's sing a song!\n");
          break;
        case 'f':
          print("Forward\n");
          servo_speed(14, -100);
          servo_speed(15, 100); 
				pause(2000);
				servo_stop();
          break;
        case 'b':
          print("Rotation!\n");
          servo_speed(14, -100);
          servo_speed(15, 100); 
				pause(2000);
				servo_stop();
				servo_angle(16, 0);                         // P16 servo to 0 degrees
          pause(500);                                 // Allow 1/2 second to get there
          servo_setramp(16, 7);                       // Change by up to 7/10 degree/20 ms 
          servo_angle(16, 1800);                      // P16 servo to 180 degrees
          pause(500);
          servo_angle(16, 900);
          pause(1000);                                // Allow 6 seconds to get there
                                                // (with ramping in effect)
          servo_stop();                               // Stop servo process 
				break;
        case 'x':
          wav_stop();                                      // Stop playing
          break;
        case 'r':
          cog_ptr[6] = cog_run(&robot,64);                //Ask a cog to run the function robot()
          break;
        case 'n':
          cog_end(cog_ptr[7]);
          cog_end(cog_ptr[6]);
          break;
        default:
           print("%c", (char) ch);
      }     
      XeeChange = 0;
    }   
    pause(1);
  }    

  return 0;
}


void XBee(){
   
   putchar(CLS);
   fdserial_rxFlush(xbee);
   while(1){
     ch = fdserial_rxChar(xbee);
     XeeChange = 1;
     fdserial_txChar(xbee, ch);
     fdserial_txFlush(xbee);
   }
}  

void music(int ch){
  wav_stop();
  wav_play(WAVfile[ch-(int)'1']);                 // Pass the wavfile name to wav player (cost 2 core)
  wav_volume(6);                                  // Adjust volume
}  

void robot(){
  lockR = locknew();                              // Check out a lock
  servo_angle(PIN_SERVO_MID, 900);                // Turn the standard servo to 90 degrees
  servo_stop();                                   // Close those Cogs which control the servo 
  cog_ptr[7] = cog_run(&PING,16);                 // Ask a cog to run the function PING()
  while(1){
    pause(10);
    while(lockset(lockR));                        // Set the lock
      if(cmDist>=40){               
        drive_speeds(50, 50);                     
        pause(100);
        turn = rand()%2;
      }
      else if(cmDist>=20){
        if (turn)
          drive_speeds(50, -50);          
        else
          drive_speeds(-50, 50);
        pause(100);
      }
      else
      {
        drive_speeds(-50, -50);          
        pause(100);
      }
      servo_stop();
      degreeindex=(++degreeindex)%20;
      servo_angle(PIN_SERVO_MID, degree[degreeindex]);
      pause(50);
      servo_stop();
      cog_ptr[7] = cog_run(&PING,16);    
      lockclr(lockR);

  }    
}  

void PING(){                //Use Ping))) to measure distance
  while(lockset(lockR));   //Set the lock 
    cmDist = ping_cm(17);   //get the distance
    lockclr(lockR);        // Clear the lock
    cog_end(cog_ptr[7]);    //close itself
}  


char char2lowercase (char c) {
	return ('A'<=c && c<='Z') ? c+32 : c;
}



 