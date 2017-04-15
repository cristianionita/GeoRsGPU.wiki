# How to add new equations

1. Add a new enum value *X* in `RasterCommand.h`.
2. Add a new struct named Kernel*X* in `DemKernels.cuh`.
3. Update the switch statement in `GpuBlockProcessor::processBlock` (file `GpuBlockProcessor.cu`).
4. Update the command line mapping in `CommandLineParser::CommandLineParser` (file `CommandLineParser.cpp`)