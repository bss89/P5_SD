Commands

	Execute in Google Collab or Jupyter Notebook

-----------------------------------------------------------------------------------------------------
						FUNCTIONAL DESCRIPTION 
-----------------------------------------------------------------------------------------------------

This project implements a cumulative histogram using the Intel TBB library.

Given a vector of numerical values and a set number of bins, the goal is to compute
the accumulated number of elements within each histogram range.

The parallel algorithm follows these steps:

The input vector is divided into chunks so that multiple threads can process data concurrently.

Each thread computes a local histogram over its assigned range.

Local histograms are merged into a global histogram using parallel_reduce.

Once the standard histogram is computed, a prefix sum ( scan() ) is applied to obtain the accumulative histogram.


-----------------------------------------------------------------------------------------------------
						CODE STRUCTURE
-----------------------------------------------------------------------------------------------------

P5_SD.ipynb

Main file containing the full implementation.

