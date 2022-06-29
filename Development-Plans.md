# `pyttb` Development Plans

### Tensor ###

Matlab Tensor Toolbox methods [`pyttb` methods, types]:
* [x] __and__         - Logical AND (&) for tensors. [__logical_and__, method]
* [ ] __collapse__    - Collapse tensor along specified dimensions. [__collapse__, method] [partial implementation complete, blocked on dependency](#8)
* [x] __contract__    - Contract tensor along two dimensions (array trace).[__contract__, method]
* [x] __disp__        - Command window display of a tensor. [**\_\_str\_\_**, method]
* [x] __display__     - Command window display of a tensor. [**\_\_repr\_\_**, method]
* [x] __double__      - Convert tensor to double array. [__double__, method]
* [x] __end__         - Last index of indexing expression for tensor. [__end__, method]
* [x] __eq__          - Equal (==) for tensors. [**\_\_eq\_\_**, method]
* [x] __exp__         - Exponential for tensors. [__exp__, method]
* [x] __find__        - Find subscripts of nonzero elements in a tensor. [__find__, method]
* [x] __full__        - Convert to a (dense) tensor. [__full__, method]
* [x] __ge__          - Greater than or equal (>=) for tensors. [**\_\_ge\_\_**, method]
* [x] __gt__          - Greater than (>) for tensors. [**\_\_gt\_\_**, method]
* [x] __innerprod__   - Efficient inner product with a tensor. [__innerprod__, method]
* [x] __isequal__     - for tensors. [__isequal__, method]
* [ ] isscalar        - False for tensors. (removed)
* [x] __issymmetric__ - Verify that a tensor X is symmetric in specified modes. [__issymmetric__, method]
* [x] __ldivide__     - Left array divide for tensor. [**\_\_truediv\_\_**, method]
* [x] __le__          - Less than or equal (<=) for tensor. [**\_\_le\_\_**, method]
* [x] __lt__          - Less than (<) for tensor. [**\_\_lt\_\_**, method]
* [x] __mask__        - Extract values as specified by a mask tensor. [__mask__, method]
* [x] __minus__       - Binary subtraction (-) for tensors. [**\_\_sub\_\_**, method]
* [x] __mldivide__    - Slash left division for tensors. [**\_\_truediv\_\_**, method]
* [x] __mrdivide__    - Slash right division for tensors. [**\_\_rtruediv\_\_**, method]
* [x] __mtimes__      - tensor-scalar multiplication. [**\_\_mul\_\_**, **\_\_rmul\_\_**, method]
* [x] __mttkrp__      - Matricized tensor times Khatri-Rao product for tensor. [__mttkrp__, method]
* [x] __ndims__       - Return the number of dimensions of a tensor. [__ndims__, property]
* [x] __ne__          - Not equal (~=) for tensors. [**\_\_ne\_\_**, method]
* [x] __nnz__         - Number of nonzeros for tensors. [__nnz__, property]
* [x] __norm__        - Frobenius norm of a tensor. [__norm__, method]
* [x] __not__         - Logical NOT (~) for tensors. [__logical_not__, method]
* [x] __nvecs__       - Compute the leading mode-n vectors for a tensor.
* [x] __or__          - Logical OR (|) for tensors. [__logical_or__, method]
* [x] __permute__     - Permute tensor dimensions. [__permute__, method]
* [x] __plus__        - Binary addition (+) for tensors. [**\_\_add\_\_**, method]
* [x] __power__       - Elementwise power (.^) operator for a tensor. [**\_\_pow\_\_**, method]
* [x] __rdivide__     - Right array divide for tensors. [**\_\_rtruediv\_\_**, method]
* [x] __reshape__     - Change tensor size. [__reshape__, method]
* [ ] __scale__       - Scale along specified dimensions of tensor. [dependency](#8)
* [x] __size__        - Tensor dimensions. [__shape__, property]
* [x] __squeeze__     - Remove singleton dimensions from a tensor. [__squeeze__, method]
* [x] __subsasgn__    - Subscripted assignment for a tensor. [**\_\_setitem\_\_**, method]
* [x] __subsref__     - Subscripted reference for tensors. [**\_\_getitem\_\_**, method]
* [x] __symmetrize__  - Symmetrize a tensor X in specified modes. [__symmetrize__, method]
* [x] __tenfun__      - Apply a function to each element in a tensor. [__tt_tenfun__, pyutil]
* [x] __tensor__      - Create tensor. Made different initializations explicit [__from_data__, __from_tensor_type__, __from_function__, method]
* [x] __times__       - Array multiplication for tensors. [**\_\_mul\_\_**, method]
* [ ] transpose       - not defined on tensors [removed]
* [ ] ttm             - Tensor times matrix.
* [x] __ttsv__        - Tensor times same vector in multiple modes. [__ttsv__, method]
* [ ] ttt             - Tensor multiplication (tensor times tensor). [dependecy](#8)
* [x] __ttv__         - Tensor times vector. [__ttv__, method]
* [x] __uminus__      - Unary minus (-) for tensors. [**\_\_neg\_\_**, method]
* [x] __uplus__       - Unary plus (+) for tensors. [**\_\_pos\_\_**, method] 
* [x] __xor__         - Logical EXCLUSIVE OR for tensors. [__logical_xor__, method]

