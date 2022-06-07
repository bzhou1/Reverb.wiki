STRUCTURAL PLAN:
	•	Reverb.py (main game file and playingGame mode)
	•	beatDetection.py (holds class BeatDetection)
	•	windowAnimations.py (holds how window moves) 
	•	helperFunctions.py (holds button class, etc.)
	•	pictures folder (holds all sprites and text images in .png format)
	•	songs folder (holds all song files)

ALGORITHMIC PLAN:

BEAT DETECTION:
	•	Sample rate of .wav file == 44100 hz/sec
	•	If one chunk == 1024 samples, then there are 43 (44100/1024) chunks per second.
	•	Initializes ring buffer of length 43 using numpy.zeros 
	•	Compares instant sound energy of 1 chunk (1024 samples) to the average sound energy ring buffer of 43 chunks (~1 second). 
	•	If instant sound energy > average of buffer * sensitivity, beat detected!

AUDIO VISUALIZER
	•	Applies a Fast Fourier Transform (FFT) to the audio data that is continuously read using PyAudio's callback function.
	•	Graphs the magnitude of the FFT vs. the frequency range of the audio signal for visualization using CMU 112 graphics.

LOADING IMAGES
	•	Finds and loads images recursively into a dictionary where key == filename and value == path

FINDING SONGS
	•	Finds and creates button through Button class for each song found recursively

OOP
	•	beatDetection
	•	instrumentThrown
	•	Dot
	•	Button