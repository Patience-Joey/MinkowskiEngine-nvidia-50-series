# 仍然建议保留你之前的编译宏（NVTX 禁用/ to_address 宏）
export CFLAGS="${CFLAGS} -DNVTX_DISABLE"
export CXXFLAGS="${CXXFLAGS} -DNVTX_DISABLE -D_LIBCUDACXX_HAS_TO_ADDRESS=0"
export TORCH_NVCC_FLAGS="-Xfatbin -compress-all"
# （可选）只保留你实际 GPU 架构以加速编译，例如 8.9/9.0：
export TORCH_CUDA_ARCH_LIST="12.0"
export CMAKE_CUDA_ARCHITECTURES="12.0"
export FORCE_CUDA=1
export MAX_JOBS=$(nproc)
export BLAS=openblas

# 清掉上次的 build 产物再装
python setup.py clean
rm -rf build
python3 setup.py install --blas=openblas --force_cuda
