By Benjamin Davis and Evan Love
## Overview
The implementation creates a real-time Gaussian blur effect on a 160x120 image displayed through a VGA interface at 640x480 resolution. The system uses a 3x3 kernel for the blur operation and allows switching between the original and blurred image using a hardware button (KEY[3]).

## System Architecture

### Memory Organization
- The original image is stored in a MIF file with 19,200 entries (160x120 pixels)
- Each pixel is stored as a 24-bit value (8 bits each for R, G, B)
- The system uses double buffering to prevent tearing and ensure smooth display

### Line Buffer Implementation
The line buffer module manages pixel neighborhood access required for the blur operation:
1. Maintains two line buffers (160 pixels each) to store previous rows
2. Provides access to the 3x3 pixel neighborhood around the current pixel
3. Handles edge cases by repeating border pixels
4. Outputs nine pixels for each position: center, four adjacent (left, right, top, bottom), and four diagonal neighbors

### Gaussian Blur Processing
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

### Pipeline Stages
The blur operation occurs in two stages:
1. Stage 1: Weighted sum calculation
   - Accumulates weighted values for each color channel
   - Applies clamping to prevent overflow
2. Stage 2: Output generation
   - Normalizes the results
   - Generates valid signal for synchronized output

### Display Integration
The system integrates with the VGA display through:
1. Scaling from 160x120 to 640x480 using PIXEL_VIRTUAL_SIZE of 4
2. Double buffering to prevent display artifacts
3. Real-time switching between original and blurred images
4. Synchronized timing with VGA refresh rate

### Memory Access Pattern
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

## Limitations
- Fixed blur kernel size (3x3)
- Minor image shift due to pipeline delays
- Fixed scaling factor (4x)
- Processing limited to 160x120 input resolution