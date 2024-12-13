By Benjamin Davis and Evan Love
# Overview
The implementation creates a real-time Gaussian blur effect on a 160x120 image displayed through a VGA interface at 640x480 resolution. The system uses a 3x3 kernel for the blur operation and allows switching between the original and blurred image using a hardware button (KEY[3]).

# System Architecture

# Memory Organization
- The original image is stored in a MIF file with 19,200 entries (160x120 pixels)
- Each pixel is stored as a 24-bit value (8 bits each for R, G, B)
- The system uses double buffering to ensure it displays smoothly

# Line Buffer Implementation
The line buffer module is crucial for our Gaussian Blur operation as it needs 
to maintain access to the 3x3 neighborhood pixels for our calculation.

### Buffer Structure
The buffer uses two arrays to store our pixel data, each buffer holding 
an entire row of pixels which is 160 pixels, and each pixel being 24 bits (8 each for R,G,B).

### Data Flow Process
As new pixels are read from the memory, they enter the system one at a time. When these pixels
enter, they come directly from the memory read and are stored into the memory_read row, and 
stores the top row in line_buffer1 and the row below in line_buffer2.

### Edge Case Handling
For the edge cases, when it does not have a pixel to a certain direction of it, it uses the 
current pixels value as a replacement.

### Timing and Synchronization
This buffer updates each clock cycle, and maintains synchronization using 
the VGA timing ensuring that the pixel neighborhood is always available.

This line buffer ensures that the gaussian blur filter constantly
has values to calculate the blur, which allows us to have real-time 
processing of our image data and switch between the blurred and unblurred
image.

## Gaussian Blur Processing
The gaussian_blur_fsm module implements the blur calculation:
1. Uses a weighted average of the 3x3 pixel neighborhood
2. Weight distribution:
   - Center pixel: weight 2 (shifted left by 1)
   - Adjacent pixels (left, right, top, bottom): weight 2 each
   - Corner pixels (diagonals): weight 1 each
3. Process for each color channel (R, G, B):
   - Accumulates weighted sum in 12-bit registers to prevent overflow
   - Normalizes result by dividing by 8 (shift right by 3)
   - Clamps values to prevent color overflow (0-255 range)

## Pipeline Stages
The blur operation occurs in two stages:
1. Stage 1: Weighted sum calculation
   - Accumulates weighted values for each color channel
   - Applies clamping to prevent overflow
2. Stage 2: Output generation
   - Normalizes the results
   - Generates valid signal for synchronized output

## Display Integration
The system integrates with the VGA display through:
1. Scaling from 160x120 to 640x480 using PIXEL_VIRTUAL_SIZE of 4
2. Double buffering to prevent display artifacts
3. Real-time switching between original and blurred images
4. Synchronized timing with VGA refresh rate

## Memory Access Pattern
For each pixel position (x,y):
1. Calculates memory address: (x/4) + ((y/4) * 160)
2. Reads 3x3 neighborhood from line buffers
3. Processes blur calculation
4. Outputs result synchronized with VGA timing

## Implementation Details

### Key Signal Paths
1. Input path:
   - Memory read → Line buffer → Neighborhood collection
2. Processing path:
   - Neighborhood pixels → Weighted sum → Normalization → Output
3. Display path:
   - Output selection (original/blurred) → VGA signal generation

### Timing Considerations
- Maintains synchronization with 50MHz clock
- Accounts for pipeline delays in blur calculation
- Ensures proper timing for VGA signal generation
- Handles memory read latency through buffering

### Hardware Resource Usage
The implementation efficiently uses FPGA resources:
- Line buffers implemented in block RAM
- Fixed-point arithmetic for blur calculations
- Pipelined operations for improved throughput
- Double buffering for smooth display

## Results
The implementation achieves:
1. Real-time Gaussian blur effect
2. Smooth transition between original and blurred images
3. Proper color preservation
4. Stable display output at 640x480 resolution

Here is the image before we blur it:
//![Screenshot_20241213_162112_Gallery](https://github.com/user-attachments/assets/125d1ff2-5e44-4775-b60f-aad42050a387)
<img src="https://github.com/user-attachments/assets/125d1ff2-5e44-4775-b60f-aad42050a387" width="500"/>
And here is the image after we blur it:
![Screenshot_20241213_162020_Gallery](https://github.com/user-attachments/assets/cb9a947e-05fa-46b4-b4a6-9ff53a2baf60)


Below is a link to a video that shows the filter in action.

https://youtube.com/shorts/l7T1CBj3AhU?si=eJ4D9Danj8kH_ipS


## Limitations
- Fixed blur kernel size (3x3)
- Minor image shift due to pipeline delays
- Fixed scaling factor (4x)
- Processing limited to 160x120 input resolution