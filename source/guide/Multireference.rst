

多参考态计算
================================================

基于DFT、MP2、CCSD(T)等的单参考态方法，在计算电子结构足够简单的单参考态体系（如普通有机分子）时，往往能得到不错的精度。但对于电子结构更加复杂的体系，如过渡金属配合物（尤其是开壳层配合物、涉及反铁磁耦合的配合物、镧系元素配合物等），单参考态方法的波函数定性错误，能量、性质也往往不可靠。对于该类体系，需要进行多参考态计算。

BDF支持基于多组态自洽场（MCSCF）参考态的多参考态计算。除用MCSCF方法进行只考虑静态相关的计算外，还可以在CASPT2、NEVPT2、SDSPT2、PASPT2、ic-MRCISD等理论级别下进一步考虑动态相关。初始猜测活性轨道除了从正则轨道（CMO）、MP2自然轨道等产生外，还可用iCAS方法自动产生，极大地提高了MCSCF收敛至正确解的成功率。此外，BDF还可以用iCI方法加速MCSCF计算。传统的完全活性空间自洽场（CASSCF）算法只能计算约CAS(18,18)的活性空间，而基于iCI的iCISCF(2)算法可计算高达CAS(60,60)的活性空间，如不进行轨道优化（即进行CASCI计算）或活性电子数较少，可计算的活性轨道数甚至可以达到数百个，甚至所有轨道（即进行Full CI计算）。相对论方面，BDF还可进行考虑旋轨耦合的iCI计算（iCISO或SOiCI），以及二分量、四分量iCI计算等。

CASSCF计算：基本知识
----------------------------------------------------------

CASSCF计算与HF计算类似，都是通过迭代优化轨道，最小化体系的能量。但与HF不同，CASSCF计算除指定电荷和自旋多重度，还需要指定活性空间，即指定哪些轨道是活性轨道。在计算过程中，活性轨道的占据数允许取0到2之间的任意值，包括小数；除活性轨道外的所有其他轨道要么占据数为2（双占轨道），要么占据数为0（空轨道）。在CASSCF计算中，程序通过优化双占、活性、空轨道，最小化体系能量，即试图考虑更多的电子相关；如果不允许双占轨道和空轨道变化，只允许活性轨道彼此混合、改变占据数，这样的方法称为CASCI，其精度一般低于CASSCF，但计算量较CASSCF小一个数量级左右，且没有不收敛问题。m个活性电子、n个活性轨道的CASSCF或CASCI计算，可简记为CAS(m,n)。固定n时，m越接近n，计算量越大；固定m和n的比例时，计算量随n的增加而按阶乘速度增加。因此，若不进行任何近似，在普通服务器节点上只能进行最大约CAS(18,18)的计算，而很难进行例如CAS(20,20)或更大的计算。然而，得益于BDF独有的iCI方法，当使用iCI加速计算时，BDF所能计算的活性空间大小远大于此数，例如可在普通节点上进行CASSCF(60,60)计算；若用CASCI，或活性电子数远小于活性轨道数，可计算的活性空间甚至可以达到数百轨道量级。

一般而言，活性轨道需要选择那些受强电子相关影响比较明显的轨道，因为只有这些轨道的占据数才会显著偏离0、2。单占轨道即使受电子相关影响不强，也要纳入活性空间，因为一般CASSCF/CASCI算法不支持占据数为1的非活性轨道。例如：
1. 对于过渡金属配合物，选择所有价层d轨道（如对单核Fe选择5个3d轨道，双核Cu配合物选择两个金属各5个3d轨道，共10个3d轨道），如果计算成本允许，最好还考虑double shell轨道（如对第一过渡周期配合物，除3d外还选择5个4d轨道），可以用iCAS方法选取；尽管double shell轨道的占据数往往非常接近0，但经验表明这些轨道对于过渡金属自旋态转变、氧化还原电势等至关重要。d轨道全空或全满，且没有氧化还原活性的金属离子（如Zn(II)，Sc(III)），可以不选择价层d轨道；
2. 对于镧系配合物，选择所有4f轨道；
3. 对于SN2/原子攫取反应A + B-C -> A-B + C，选择A的孤对电子轨道/自由基轨道，以及B-C的sigma和sigma*轨道；
4. 对于激发态计算，选择所有激发过程中会明显涉及的轨道，往往包括但往往不限于HOMO和LUMO；
5. 对于开壳层化合物（如自由基、开壳层金属配合物等），所有单占轨道必须纳入活性空间；
6. 若同时涉及以上的多条规则，所需选的轨道为以上各规则的总和；
7. 若由此选择得到的活性空间太大，无法完成计算，可舍去一部分较不重要的活性轨道，只把最重要的那些轨道纳入活性空间，但需要留意由此引入的误差。

与活性轨道类似，双占轨道的数目也需要用户指定，但用户一旦指定活性轨道以后，一般无需再指定具体哪些轨道是双占轨道，只需给出双占轨道的总数即可，因为一般而言，双占轨道的能量必然低于空轨道。然而，活性轨道未必高于所有双占轨道，也未必低于所有空轨道。

最后需要指出的是，除非活性空间大到包含了几乎所有轨道，否则CASSCF计算只考虑了静态相关（即活性空间内的电子相关），但遗漏了动态相关（即总电子相关减去静态相关），因此虽然CASSCF波函数相比HF波函数常常有定性改善（如HF波函数有时有自旋污染，或会破坏空间对称性，但CASSCF波函数严格没有自旋污染，且当活性空间选择合适时可以保持空间对称性），但定量上结果仍然不可靠。为得到定量上可靠的结果，需要用MRPT2等方法考虑动态相关，详见本章后续小节。

CASSCF计算示例：态特定（state-specific）计算
----------------------------------------------------------

假设我们要对丁二烯的基态进行CASSCF(4,4)计算，其中活性轨道包括丁二烯的两个pi和两个pi*轨道，溶剂为水。一般采取的方法是先进行一个HF计算（文件名为butadiene-HF.inp），注意添加molden关键字将轨道输出至molden文件，以便对轨道进行可视化：

.. code-block:: bdf

  $COMPASS
  Title
   C4H6 Molecule test run
  Basis
   cc-pvdz
  Geometry
   C             0.000000       1.386400       0.000000
   C             0.000000      -1.386400       0.000000
   C             2.099700       2.794200       0.000000
   C            -2.099700      -2.794200       0.000000
   H            -1.845200       2.307000       0.000000
   H             1.845200      -2.307000       0.000000
   H             3.968500       1.930200       0.000000
   H            -3.968500      -1.930200       0.000000
   H             2.015100       4.847500       0.000000
   H            -2.015100      -4.847500       0.000000
  END geometry
  unit
  bohr
  $END
  
  $xuanyuan
  $end
  
  $SCF
  RHF
  solvent # remove these four lines for calculations in gas phase
  water
  solModel
  iefpcm
  molden
  $END

从输出文件和轨道图不难发现：
1. 需要包括在活性空间内的两个pi和两个pi*轨道，刚好是Au不可约表示的两个能量最低的轨道，及Bg不可约表示的两个能量最低的轨道（该结论通过从HOMO开始往低能量、高能量逐个作轨道图容易发现）；
2. 除这两个pi轨道之外，共有7个Ag不可约表示的双占轨道，及6个Bu不可约表示的双占轨道。该结论仅需读取输出文件中各不可约表示的轨道占据数即可，无需逐一对轨道作图：

.. code-block:: bdf

 Irreps:        Ag      Bg      Au      Bu

 detailed occupation for iden/irep:      1   1
    1.00 1.00 1.00 1.00 1.00 1.00 1.00 0.00 0.00 0.00
    0.00 0.00 0.00 0.00 0.00 0.00 0.00 0.00 0.00 0.00
    0.00 0.00 0.00 0.00 0.00 0.00 0.00 0.00 0.00 0.00
    0.00 0.00
 detailed occupation for iden/irep:      1   2
    1.00 0.00 0.00 0.00 0.00 0.00 0.00 0.00 0.00 0.00
    0.00
 detailed occupation for iden/irep:      1   3
    1.00 0.00 0.00 0.00 0.00 0.00 0.00 0.00 0.00 0.00
    0.00
 detailed occupation for iden/irep:      1   4
    1.00 1.00 1.00 1.00 1.00 1.00 0.00 0.00 0.00 0.00
    0.00 0.00 0.00 0.00 0.00 0.00 0.00 0.00 0.00 0.00
    0.00 0.00 0.00 0.00 0.00 0.00 0.00 0.00 0.00 0.00
    0.00 0.00
 Alpha       7.00    1.00    1.00    6.00

因此，针对本例，做CASSCF计算时只需指定各个不可约表示下的活性轨道、双占轨道数目，即可保证程序正确识别要把哪些轨道纳入活性空间，因为程序默认所有活性轨道都比同不可约表示下的双占轨道高，且比同不可约表示下的空轨道低。如果事实并非如此，则需要在准备初猜时交换轨道，或改用iCAS等其他初猜，见后文。

据此，将HF轨道文件butadiene-HF.scforb复制为butadiene-MCSCF.scforb，然后撰写以下输入文件butadiene-MCSCF.inp：

.. code-block:: bdf

  $COMPASS
  Title
   C4H6 Molecule test run
  Basis
   cc-pvdz
  Geometry
   C             0.000000       1.386400       0.000000
   C             0.000000      -1.386400       0.000000
   C             2.099700       2.794200       0.000000
   C            -2.099700      -2.794200       0.000000
   H            -1.845200       2.307000       0.000000
   H             1.845200      -2.307000       0.000000
   H             3.968500       1.930200       0.000000
   H            -3.968500      -1.930200       0.000000
   H             2.015100       4.847500       0.000000
   H            -2.015100      -4.847500       0.000000
  END geometry
  unit
  bohr
  saorb # use symmetry-adapted orbitals
  $END
  
  $xuanyuan
  $end
  
  $SCF
  RHF
  solvent # remove these four lines for calculations in gas phase
  water
  solModel
  iefpcm
  guess
  read # read butadiene-MCSCF.scforb
  $END
  
  $MCSCF
  close # number of closed-shell orbitals for every irrep
   7   0   0   6
  active # number of open-shell orbitals for every irrep
   0   2   2   0
  actele # number of active electrons
   4
  spin # spin multiplicity
   1
  symmetry # irrep number of the electronic state
   1
  molden
  guess
  hforb
  solvate # remove this line for calculations in gas phase
  superci
  $END

相比普通的HF计算，输入文件有以下几点需要注意：

1. `compass` 模块建议增加 `saorb` 关键字。该关键词有两个效果：（1）AO双电子积分将在 `xuanyuan` 模块即计算出来并写到硬盘（即采用integral conventional模式进行计算），而不是到 `scf` 模块才计算出来、即算即用。这样可以避免在 `mcscf` 模块中重复计算双电子积分，节省计算量；（2）AO双电子积分不是直接存储的，而是先进行点群对称化，转化为群轨道（GO）基下的积分再存储的，对于高对称性的分子，这可以节省硬盘存储和I/O开销。（个别比较早的BDF版本加 `saorb` 有bug，计算会报错停止，此时可去掉 `saorb` 再试，代价是计算量可能增加。）
2. 本算例中采用HF作为MCSCF的初猜，因此先写 `scf` 模块，再写 `mcscf` 模块。 `mcscf` 模块中的 `guess hforb` 即为读取HF计算的波函数的意思。因之前已做过HF计算，可以读取之前收敛的HF波函数以节省时间。
3. 对于考虑点群对称性的计算，需要对每个不可约表示分别指定双占轨道（close）和活性轨道（active）的数目，这有助于计算收敛到预期的解。
4. `superci` 是MCSCF的一种收敛算法，对于收敛足够简单的体系（如多数闭壳层有机体系）， `superci` 比默认的 `quasi` 效率高。对于收敛困难的体系，可去除 `superci` 关键词。

输出文件的MCSCF部分打印一些初始信息后，即进行迭代：

.. code-block:: bdf

        Iter  MIC INN        Energy                Energy(Approx)    DeltaE    OrbGrad(0)  OrbGrad(1)   MaxRot       NLin NAug
  Natural occupation number of Symm =    2
     1.91529   0.04053
  Natural occupation number of Symm =    3
     1.95553   0.08865
  Jacobi rotation coverged after    1     -154.97843412     -154.97843412        0.00000000
   MACRO   1   0   0.   -154.978434115323         0.000000000000   -.8356E-02  0.9329E-01  0.9329E-01  0.0000E+00      0    0
  
   Output to Molden format ...
  
  Natural occupation number of Symm =    2
     1.90155   0.04863
  Natural occupation number of Symm =    3
     1.94763   0.10219
  Jacobi rotation coverged after    1     -154.98296976     -154.98296976        0.00000000
   MACRO   2   0   0.   -154.982969757823         0.000000000000   -.4536E-02  0.7692E-01  0.7692E-01  0.0000E+00      0    0
  
  ...
  
  Natural occupation number of Symm =    2
     1.88966   0.06025
  Natural occupation number of Symm =    3
     1.93542   0.11468
  Jacobi rotation coverged after    1     -154.99100193     -154.99100193        0.00000000
   MACRO  19   0   0.   -154.991001930080         0.000000000000   -.8550E-09  0.8070E-04  0.8070E-04  0.0000E+00      0    0
  
      State Averaged ci energy      -154.99100193

当DeltaE、OrbGrad(0)、OrbGrad(1)均很小时，计算收敛，据此可以判断计算离收敛还有多远，此外也有助于及时识别不收敛的情形，从而手动终止计算、调节收敛参数后重试。可以在 `mcscf` 模块中用 `conv` 关键词改变默认的收敛限（能量1.d-8，轨道梯度1.d-4），如

.. code-block:: bdf

  $mcscf
  ...
  conv
  1.d-6 1.d-3
  $end

表示将能量收敛限设为1.d-6，轨道梯度收敛限设为1.d-3。对于打开iCI的计算，因iCI固有的数值噪音影响，往往要将收敛阈值设得比默认值更松，具体见后文。

收敛后，程序打印收敛的MCSCF能量-154.99100193 au，低于HF能量-154.93708458 au，两者之差代表pi、pi*轨道对静态相关能的贡献。由最后一步迭代的自然轨道占据数信息，还可得知两个pi轨道的占据数分别为1.94、1.89，而两个pi*轨道的占据数分别为0.11、0.06。显然，丁二烯的占据pi轨道接近全满而并非全满，空pi*轨道接近全空而非全空。实际上，如果把所有轨道都纳入活性空间（即进行Full CI计算），一般会发现所有轨道都既非严格全满，又非严格全空，但大部分轨道都很接近全满或很接近全空。因此，CASSCF只把一部分轨道包括在活性空间内，是一种近似处理。

稍后还打印基态的波函数成分信息：

.. code-block:: bdf

  *********** state  0 ***********
  Important ocfg:
      0 20200000000000000000000000000000       0     9.560648e-01  91.405983
      1 00220000000000000000000000000000       0    -1.761271e-01   3.102075
      2 11110000000000000000000000000000       0    -1.399446e-01   1.958450
      3 11110000000000000000000000000000       1    -1.255372e-01   1.575959
      4 20020000000000000000000000000000       0    -8.412867e-02   0.707763
      5 22000000000000000000000000000000       0    -7.727622e-02   0.597161
      6 02200000000000000000000000000000       0    -7.008095e-02   0.491134
      7 02020000000000000000000000000000       0     3.784692e-02   0.143239
      8 11020000000000000000000000000000       0     9.523254e-03   0.009069
      9 02110000000000000000000000000000       0    -9.503217e-03   0.009031
     10 20110000000000000000000000000000       0     9.165311e-04   0.000084
     11 11200000000000000000000000000000       0    -7.190094e-04   0.000052
  check importance : 12 / 12 (  100.00)

从左到右的各列分别为：组态函数（CSF）编号、组态（CFG）成分、同一个CFG下属的CSF编号、组态系数、组态系数的模平方。例如第一行表示：第1个活性轨道双占，第2个轨道空，第3个活性轨道双占，第4个轨道空（即占据数2020）的组态，系数为0.956，占整个波函数的91.4%。为了解轨道的排列顺序，可用可视化软件打开程序产生的molden文件 `butadiene-MCSCF.mcscf.molden` ，得知第1、3个活性轨道为pi轨道，另两个为pi*轨道。这在“微观”上验证了之前的“两个pi轨道几乎全满，两个pi*轨道几乎全空”的结论。事实上，这个组态正是HF的组态；丁二烯的HF组态占据绝对主导，从侧面印证丁二烯的电子相关不是太强，即HF结果定性正确（但这不意味着HF的计算结果在定量上可靠，实际上起码要在DFT级别下考虑动态相关，才能得到定量可靠的结果）。由第2行，还可得知第1个活性轨道（pi）向第4个活性轨道（pi*）的双激发，是除HF组态以外贡献最大的组态。第3行和第4行的组态都是每个活性轨道上各有一个单电子的组态，但因为这4个单电子之间自旋耦合的方式不止一种，所以这个组态内含两个CSF，且两者的组态系数不同。

关于CASSCF轨道，另一个需要注意的问题是轨道的酉不变性。HF、DFT等轨道也有酉不变性，即随意混合不同占据轨道，或不同虚轨道，只要保证轨道仍然正交归一，那么能量不变。然而在众多可能的旋转中，有一套轨道具有特殊的优势，即正则轨道，它使Fock矩阵对角化，即使得每个轨道有确切的轨道能，相比之下其他轨道只能谈论轨道能的期望值。这也就是为什么HF轨道、DFT轨道默认是正则轨道，即我们通常所说的HOMO、HOMO-1、……，LUMO、LUMO+1、……，SOMO等。对于CASSCF的双占轨道和空轨道，也有类似结论，因此这两类轨道也一般默认是正则轨道。但对于CASSCF的活性轨道，正则轨道未必是最方便的选择，因为还可以让活性空间的密度矩阵对角化，得到具有确定占据数的轨道（即自然轨道）；不仅如此，自然轨道和正则轨道往往不一样。因此CASSCF活性轨道并没有普适的默认选择。BDF默认输出自然轨道，即其占据数是确定的，而轨道能是不确定的，由molden文件等读到的轨道能应当理解为期望值。若另一量化程序输出的是正则轨道，则轨道形状会和BDF不同，连带着波函数成分信息也不同，但这不代表其中一个软件计算错误，只要所有活性轨道张成的空间正确，结果即正确。若有需要，可在 `mcscf` 模块中添加关键词 `qcmo` ，输出正则轨道，并用正则轨道进行后续分析。

最后打印布居分析、偶极矩信息等后，程序退出：

.. code-block:: bdf

   [Mulliken Population Analysis]
    Atomic charges:
       1C      -0.1060
       2C      -0.1060
       3C      -0.0287
       4C      -0.0287
       5H       0.0313
       6H       0.0313
       7H       0.0482
       8H       0.0482
       9H       0.0552
      10H       0.0552
       Sum:    -0.0000
  
   [Lowdin Population Analysis]
    Atomic charges:
       1C      -0.0371
       2C      -0.0371
       3C      -0.0402
       4C      -0.0402
       5H       0.0286
       6H       0.0286
       7H       0.0230
       8H       0.0230
       9H       0.0256
      10H       0.0256
       Sum:    -0.0000
  ...
   [Dipole moment: a.u.]
                X          Y          Z         |u|
     Elec:  0.1407E-14  -0.1584E-16   0.0000E+00
     Nucl:  0.0000E+00   0.4441E-15   0.0000E+00
     Totl:      0.0000       0.0000       0.0000       0.0000
  
   [Dipole moment: Debye]
                X          Y          Z         |u|
     Elec:  0.3576E-14  -0.4026E-16   0.0000E+00
     Nucl:  0.0000E+00   0.1129E-14   0.0000E+00
     Totl:      0.0000       0.0000       0.0000       0.0000


CASSCF计算的初始猜测问题
----------------------------------------------------------

CASSCF优化轨道的过程会自动选取那些能最大化电子相关能的轨道，因此会自动把那些占据数偏离整数比较明显的轨道选进活性空间。然而如果初猜波函数定性错误，CASSCF往往不会收敛到合理的活性轨道，甚至根本不收敛，而且这两种情况的概率远大于HF收敛到错误解或不收敛的概率。其原因有三：
1. 随着轨道的改变，CASSCF能量具有极多的局部极小值点，因此计算很容易收敛到错误的局部极小值点；
2. 与HF不同，CASSCF能量的全局极小值点，在很多情况下并不是用户最需要的解。这是因为用户不仅希望CASSCF尽量多描述一些电子相关，往往还有一些别的要求，如（1）对于化学反应，要求反应物、过渡态、产物的活性空间定性相符，否则理论级别不统一，结果不可比；（2）希望活性轨道保持（精确或近似的）点群对称性；（3）当需要计算旋轨耦合矩阵元（SOCME）时，希望能够有足够多的活性轨道收敛到重原子附近；等等。这些额外要求导致程序优化轨道的目标和用户期望的目标并非完全一致，因此程序认为最优的轨道，用户未必认为最优，甚至有时认为完全达不到使用标准。
3. 有时，用户期望的活性空间根本就不对应CASSCF能量的局部极小值点。典型例子如计算反应A -> B，A的某个轨道在反应物中几乎是完全双占的，但在产物B中有强电子相关。从理论级别统一的角度，原则上必须让A和B收敛到定性相符的活性空间，因此这个轨道不仅在计算B时需要包括进活性空间，在计算A时也需要包括。然而因为这个轨道对A的电子相关几乎没有贡献，所以在计算A时，这个轨道容易转出活性空间，导致收敛到错误解。
情况3一般只有通过改为用CASCI计算才能解决，但代价是精度降低。因此对于情况1和情况2，一般会尽量尝试指定合适的初猜轨道，然后使用适当的收敛算法进行CASSCF计算，只有实在不能收敛到目标解时，才改用CASCI。

初猜轨道的选取一般分两步：
1. 产生一套合适的轨道，如HF轨道、MP2自然轨道、局域轨道等。轨道的总数一般等于基函数数目；
2. 根据用户对活性轨道数目和成分的需要，从这套轨道里选择一部分作为活性轨道，其余作为双占轨道和空轨道。

前述例子是用HF正则轨道作为初猜轨道的，这是最节省人力的一种做法（即输入文件撰写最容易），但往往不是最有利于收敛（也就是最节省机时）的做法，因为HF计算时没有考虑电子相关，因此得到的轨道并不是最有利于考虑电子相关的轨道，而更像是最适合描述电离过程和电子亲和过程的轨道（根据Koopmans定理）。因此，起码对较小的分子、较大活性空间的计算而言，用MP2自然轨道代替HF轨道，往往可以得到更好的收敛性。仍以上述丁二烯为例，改用以下输入文件butadiene-MP2.inp产生初猜：

.. code-block:: bdf

  $COMPASS
  Title
   C4H6 Molecule test run
  Basis
   cc-pvdz
  Geometry
   C             0.000000       1.386400       0.000000
   C             0.000000      -1.386400       0.000000
   C             2.099700       2.794200       0.000000
   C            -2.099700      -2.794200       0.000000
   H            -1.845200       2.307000       0.000000
   H             1.845200      -2.307000       0.000000
   H             3.968500       1.930200       0.000000
   H            -3.968500      -1.930200       0.000000
   H             2.015100       4.847500       0.000000
   H            -2.015100      -4.847500       0.000000
  END geometry
  unit
  bohr
  saorb # use spin-adapted AOs, and store integrals on disk
  $END
  
  $xuanyuan
  $end
  
  $SCF
  RHF
  solvent # remove these four lines for calculations in gas phase
  water
  solModel
  iefpcm
  molden
  $END
  
  $traint
  MP2
  orbital
  hforb # transform AO integrals to MO integrals
  $end
  
  $mp2
  nature # natural orbitals
  molden
  $end

MP2自然轨道以molden格式输出至butadiene-MP2.mp2.molden文件，每个不可约表示下按占据数从大到小排列；占据数与整数（2、1、0）的偏离，衡量了轨道对电子相关贡献的大小。对该文件中的轨道进行可视化，容易发现第一个Bg轨道（33号轨道，占据数1.93）、第二个Bg轨道（34号轨道，占据数0.04）、第一个Au轨道（44号轨道，占据数1.94）、第二个Au轨道（45号轨道，占据数0.06）是所需的2个pi轨道和两个pi*轨道。

因此，可将butadiene-MP2.mp2.scforb复制为butadiene-MP2-MCSCF.inporb，然后用以下输入文件butadiene-MP2-MCSCF.inp进行MCSCF计算：

.. code-block:: bdf

  $COMPASS
  Title
   C4H6 Molecule test run
  Basis
   cc-pvdz
  Geometry
   C             0.000000       1.386400       0.000000
   C             0.000000      -1.386400       0.000000
   C             2.099700       2.794200       0.000000
   C            -2.099700      -2.794200       0.000000
   H            -1.845200       2.307000       0.000000
   H             1.845200      -2.307000       0.000000
   H             3.968500       1.930200       0.000000
   H            -3.968500      -1.930200       0.000000
   H             2.015100       4.847500       0.000000
   H            -2.015100      -4.847500       0.000000
  END geometry
  unit
  bohr
  saorb # use symmetry-adapted orbitals
  $END

  $xuanyuan
  $end

  # remove the whole scf block for calculation in gas phase
  $SCF
  RHF
  solvent
  water
  solModel
  iefpcm
  fockonly # do only one iteration and successfully exit
  $END

  $MCSCF
  close # number of closed-shell orbitals for every irrep
   7   0   0   6
  active # number of open-shell orbitals for every irrep
   0   2   2   0
  actele # number of active electrons
   4
  spin
   1
  symmetry # irrep number of the electronic state
   1
  molden
  guess # read $BDFTASK.inporb as initial guess
  inporb
  solvate # remove this line for calculations in gas phase
  superci
  $END

其中SCF模块的唯一作用在于指定并处理溶剂化相关参数，因此只需要迭代一次，且不用其波函数。结果发现MCSCF收敛到的解与以HF为初猜的结果相同（能量-154.9910019 au，注意严格来说只检查能量的一致性是不够的，也应该检查轨道的一致性），迭代次数只少一次（18次，以HF轨道为初猜时需19次）。此处MP2自然轨道相比HF轨道改善不大的原因是HF轨道已经是定性正确的了，但如果HF轨道与所要的活性轨道定性不符合，尤其是虚轨道过于弥散，则MP2自然轨道相比HF正则轨道可展现出明显优势。

.. note:

  1. 经测试，Avogadro软件打开BDF产生的自然轨道存在问题，建议用其他软件（如Multiwfn）打开。
  2. 占据数相比2、0偏离越多的自然轨道，越可能是需要囊括进活性空间的轨道。但这一规则也有例外，所以即使用MP2自然轨道，一般仍需观看轨道图，确定需要将哪些轨道纳入活性空间。只有当对至少数百个分子进行高通量计算，且可以接受CASSCF有一定概率收敛错误（或者有办法自动检验CASSCF是否收敛正确）的情况下，才可以在不看轨道图的情况下直接用MP2自然轨道作为初猜轨道。
  3. 占据数接近1的自然轨道也要纳入活性空间，虽然它对电子相关未必有较大贡献，但一般程序的CASSCF算法不支持非活性轨道为单占轨道，所以单占轨道必须纳入活性空间。

对于大分子、小活性空间的体系，采用MP2自然轨道可能会适得其反。虽然MP2自然轨道往往比HF正则轨道更像CASSCF活性轨道，但CASSCF双占轨道、空轨道由于不含电子相关，往往更像HF正则轨道。此时以MP2自然轨道为初猜，会导致花费较多迭代次数在双占轨道和空轨道的旋转上。此时可以考虑一些其他的技巧，例如用有限温HF轨道产生初猜，方法为在HF输入文件的基础上，在 `$scf` 块中增加

.. code-block:: bdf

  smeartemp
    20000 # unit: Kelvin. Can use other positive values too

HF正则轨道、MP2自然轨道的另一个问题在于一般比较离域。当所需的活性轨道比较局域时（例如需要将某些特定键的sigma、sigma*、pi、pi*轨道纳入活性空间），可用局域轨道（如Boys、Pipek-Mezey局域轨道等）作为初猜，方法是先做一个局域化计算（输入文件butadiene-LMO.inp），只需在butadiene-HF.inp的 `compass` 模块中添加 `nosymm` 关键词关闭点群对称性（因为LMO没有空间对称性），输入文件最后面添加

.. code-block:: bdf

  $localmo
  pipek # use Pipek-Mezey localization
  molden
  $end

此处用Pipek-Mezey局域化而非默认的（更便宜的）Boys局域化至关重要，因为Boys局域化会混合sigma和pi轨道，导致无法挑选出纯的pi活性轨道。对butadiene-LMO.local.molden中的轨道进行可视化，可以发现14、15号轨道是C=C键的局域pi轨道，32、45号轨道是C=C键的局域pi*轨道。然后再把局域轨道butadiene-LMO.localorb重命名为butadiene-LMO-MCSCF.inporb，按和butadiene-MP2-MCSCF.inp完全相同的方法撰写butadiene-LMO-MCSCF.inp，但注意因为LMO没有对称性，计算需要在C1群下做。所有和对称性有关的关键词都需要改动，例如各不可约表示下的双占、活性轨道数要改为总双占、活性轨道数（因为C1群只有一个不可约表示）：

.. code-block:: bdf

  $COMPASS
  Title
   C4H6 Molecule test run
  Basis
   cc-pvdz
  Geometry
   C             0.000000       1.386400       0.000000
   C             0.000000      -1.386400       0.000000
   C             2.099700       2.794200       0.000000
   C            -2.099700      -2.794200       0.000000
   H            -1.845200       2.307000       0.000000
   H             1.845200      -2.307000       0.000000
   H             3.968500       1.930200       0.000000
   H            -3.968500      -1.930200       0.000000
   H             2.015100       4.847500       0.000000
   H            -2.015100      -4.847500       0.000000
  END geometry
  unit
  bohr
  saorb # use symmetry-adapted orbitals
  nosymm # do not use spatial symmetry
  $END

  $xuanyuan
  $end

  # remove the whole scf block for calculation in gas phase
  $SCF
  RHF
  solvent
  water
  solModel
  iefpcm
  fockonly
  $END

  $MCSCF
  close # number of closed-shell orbitals for every irrep
   13
  active # number of open-shell orbitals for every irrep
   4
  actele # number of active electrons
   4
  spin
   1
  symmetry # irrep number of the electronic state
   1
  sortact
   2 # swap two pairs of orbitals
   16 17 # move orbitals 16 and 17 out of the active space
   32 45 # move orbitals 32 and 45 into the active space
  molden
  guess
  inporb
  solvate # remove this line for calculations in gas phase
  superci
  $END

其中用了 `sortact` 关键词调整轨道顺序，使得轨道按照双占-活性-空的顺序排列。结果能量与之前的计算一致（误差在10^(-6) Hartree量级，为正常收敛误差范围），轨道也一致，代表收敛到了同一个解。注意初猜轨道是局域轨道，并不代表收敛的轨道也是局域的，因为程序默认总是输出自然轨道。如有需要（例如活性轨道的成分混合过于严重，导致无法判断活性空间是否正确时），可在MCSCF模块中添加 `localmc` 关键词，对活性轨道进行局域化。

如果大基组/大活性空间的CASSCF计算难以收敛，但小基组/小活性空间的CASSCF计算容易收敛，可用后者作为前者的初猜。与SCF的情况类似，这需要使用 `expandmo` 模块，具体可参见expandmo相关章节。

另一个相比上述各方法往往更有效，且目前只有BDF支持的方法，是用iCAS方法产生初猜。iCAS是一系列算法的统称，包括但不限于：
1. 将价层原子轨道（VAO）投影至占据空间和虚空间，得到局域的活性轨道。输入的轨道可以是离域的，也可以是局域的。
2. 如果需要，可将第1步得到的轨道进行准正则化，得到离域的轨道，再从中挑出一部分纳入活性空间。这主要适用于计算大共轭体系，且因计算量限制，只能把一部分pi轨道纳入活性空间的情况，此时可以用大共轭体系所有的pz轨道选择一个较大的活性空间，再从中挑出少数靠近费米能级的轨道。
3. 还可以把第2步得到的离域轨道进行局域化，得到兼顾空间局域性和能量局域性的轨道。

这里仅展示一个最简单的例子。仍以上述丁二烯算例为例，撰写以下输入文件：

.. code-block:: bdf

  $COMPASS
  Title
   C4H6 Molecule test run
  Basis
   cc-pvdz
  Geometry
   C             0.000000       1.386400       0.000000
   C             0.000000      -1.386400       0.000000
   C             2.099700       2.794200       0.000000
   C            -2.099700      -2.794200       0.000000
   H            -1.845200       2.307000       0.000000
   H             1.845200      -2.307000       0.000000
   H             3.968500       1.930200       0.000000
   H            -3.968500      -1.930200       0.000000
   H             2.015100       4.847500       0.000000
   H            -2.015100      -4.847500       0.000000
  END geometry
  unit
  bohr
  saorb # use symmetry-adapted orbitals
  $END

  $xuanyuan
  $end

  $SCF
  RHF
  solvent # remove these four lines for calculations in gas phase
  water
  solModel
  iefpcm
  $end

  %cp $BDF_WORKDIR/$BDFTASK.scforb $BDF_WORKDIR/$BDFTASK.inporb

  $expandmo
  vcmo # generate CMO-like active orbitals
  minbas
  4 # number of VAOs
  1C|2P0 # name of VAOs. Atom number + element name + "|" + principal quantum number + AO type
  2C|2P0
  3C|2P0
  4C|2P0
  $end

  %cp $BDF_WORKDIR/$BDFTASK.exporb $BDF_WORKDIR/$BDFTASK.inporb

  $MCSCF
  close # number of closed-shell orbitals for every irrep
   7   0   0   6
  active # number of open-shell orbitals for every irrep
   0   2   2   0
  actele # number of active electrons
   4
  spin
   1
  symmetry # irrep number of the electronic state
   1
  molden
  guess
  inporb
  solvate # remove this line for calculations in gas phase
  superci
  $END

程序首先进行HF计算，然后在expandmo模块中产生四个碳原子的pz轨道（称为价层原子轨道，VAO），并把它们投影到占据空间和虚空间。由此可以在不观看轨道的情况下，以纯文本方式指定选择这4个pz轨道组成的轨道作为活性轨道，这有利于对大量的结构做自动化计算。关于minbas关键词中原子符号的写法，参见 `expandmo` 模块的相关说明。注意因为iCAS的初猜很好，基本不用担心初猜不够好，因此可以把产生初猜和MCSCF计算写进同一个输入文件，节省了观看初猜轨道的人工开销（当然这不代表MCSCF一定能收敛，或收敛的轨道也一定正确，只是说如果不收敛或收敛的解不对，较不可能是初猜的问题）。收敛结果与前述各方法一致。

.. note::

  expandmo模块产生的轨道先对不可约表示排序，再对轨道能排序，这一点与SCF模块直接产生的正则轨道不同，在可视化轨道时需要予以注意，各不可约表示的起始轨道编号在expandmo部分的输出中可以查到（"Start index"开头的内容）。

态平均
----------------------------------------------------------

在以下两种情况下，态特定计算通常不满足要求，需要进行态平均计算：
1. 需要计算激发态，且激发态的不可约表示和基态相同时。虽然当CI系数的初始猜测足够好时，用态特定方法也有希望将激发态优化收敛，但计算极易收敛到基态。这和SCF计算中mom算法面临的问题类似。
2. 基态属于高维不可约表示，或者说基态因空间对称性而导致存在简并性时。此时如果做态特定计算，会针对基态的一个简并分量优化轨道，从而破坏空间对称性。例如羟基自由基，因基态属于2Pi不可约表示，具有二重空间简并性，所以优化轨道时，需要最小化2Pi的两个简并分量的平均能量，否则收敛的px、py轨道尺寸会不同。注意自旋简并性没有影响，以羟基自由基为例，Ms=1/2组分和Ms=-1/2组分的能量是必然一样的，因此程序只求解Ms=1/2的态，也即虽然（非相对论情况下）羟基自由基的基态是四重简并的，但程序按二重简并处理，即只考虑空间简并性而不考虑自旋简并性。

仍以丁二烯为例，假如我们要计算S1和T1态的激发能，则我们需要平均2个单重态和1个三重态。之所以平均2个单重态（也就是不仅算S1而且也算S0），原因有二：（1）只有计算了S0态，才能将S1、T1的能量和S0态能量做差，进而计算出激发能；（2）由于前述的原因，如果只计算S1态，容易收敛到S0态。在计算前，我们还需要通过群论知识，由丁二烯的基态的电子均配对，推知基态不可约表示为Ag；由S1和T1态均以最高pi->最低pi*跃迁为主，计算最高pi和最低pi*的不可约表示（分别是Bg和Au）的直积，推知S1和T1态不可约表示均为Bu。据此即可撰写输入文件，将butadiene-MCSCF.inp的mcscf模块改为：

.. code-block:: bdf

  $COMPASS
  Title
   C4H6 Molecule test run
  Basis
   cc-pvdz
  Geometry
   C             0.000000       1.386400       0.000000
   C             0.000000      -1.386400       0.000000
   C             2.099700       2.794200       0.000000
   C            -2.099700      -2.794200       0.000000
   H            -1.845200       2.307000       0.000000
   H             1.845200      -2.307000       0.000000
   H             3.968500       1.930200       0.000000
   H            -3.968500      -1.930200       0.000000
   H             2.015100       4.847500       0.000000
   H            -2.015100      -4.847500       0.000000
  END geometry
  unit
  bohr
  saorb # use symmetry-adapted orbitals
  $END

  $xuanyuan
  $end

  $SCF
  RHF
  solvent # remove these four lines for calculations in gas phase
  water
  solModel
  iefpcm
  guess
  read # read butadiene-MCSCF.scforb
  fockonly
  $END

  $MCSCF
  close # number of closed-shell orbitals for every irrep
   7   0   0   6
  active # number of open-shell orbitals for every irrep
   0   2   2   0
  actele # number of active electrons
   4
  mixci
   3 # three irrep/spin combinations
   1 1 3 # singlet, singlet, triplet
   1 1 1 # one root for each combination
   1 4 4 # the 1st, 4th and 4th irrep
  molden
  guess
  hforb
  solvate # remove this line for calculations in gas phase
  superci
  $END

迭代收敛时的自然轨道占据数比基态更加显著地偏离整数，但这不是因为电子相关变得更强了，而是因为此时自然轨道占据数为3个态的平均占据数，由于激发态贡献导致活性轨道离完美的双占/空占据更远了：

.. code-block:: bdf

  Natural occupation number of Symm =    2
     1.31246   0.07345
  Natural occupation number of Symm =    3
     1.91905   0.69504

收敛后，程序依次打印3个态的成分，如T1态的成分信息为

.. code-block:: bdf

  spintwo    = 2
  irrep      = 3
  nstates    = 1
  ncfg       =            8
  ncsf       =            8
  ncsf full  =            8
  ndet full  =            8
  ndet eff   =            8
  
  *********** state  0 ***********
  Important ocfg:
      0 10210000000000000000000000000000       0    -9.254860e-01  85.652431
      1 21100000000000000000000000000000       0     2.911626e-01   8.477568
      2 10120000000000000000000000000000       0     1.348862e-01   1.819428
      3 01120000000000000000000000000000       0    -1.246297e-01   1.553257
      4 01210000000000000000000000000000       0     1.044598e-01   1.091185
      5 12010000000000000000000000000000       0     1.020361e-01   1.041137
      6 12100000000000000000000000000000       0    -4.375449e-02   0.191446
      7 21010000000000000000000000000000       0    -4.165915e-02   0.173548
  check importance : 8 / 8 (  100.00)

注意此处spintwo为自旋量子数的2倍，即自旋多重度减1。由成分信息可以看出，T1态的主要组态相比S0主要组态（2020）而言，是从第一个活性轨道到第四个活性轨道的单激发。

随后可以读出三个态两两之间的激发能，跃迁偶极矩，以及振子强度。其中基态到激发态的激发能还会被换算为波长：

.. code-block:: bdf

   *** Electric transition dipole moments (Au) ***
  State  I   J   DE/eV            X            Y            Z            |u|        f / Osc.
         2   1   8.5534          0.0000       0.0000       0.0000       0.0000       0.0000
         3   1   3.4124          0.0000       0.0000       0.0000       0.0000       0.0000
         3   2  -5.1410          0.0000       0.0000       0.0000       0.0000       0.0000
  
   *************** UV-Vis Spectrum information ****************
  State  I   J   DE/eV    Lamda/nm       X            Y            Z            |u|        f / Osc.
         2   1   8.5534     145.1       0.0000       0.0000       0.0000       0.0000       0.0000
         3   1   3.4124     363.6       0.0000       0.0000       0.0000       0.0000       0.0000

接下来打印三个态的绝对能量，并再次打印S1和T1的激发能。注意因为此时的CASSCF轨道兼顾了三个态的精度，因此不再是对于S0态而言最优的轨道，导致S0态的能量（-154.9855161 a.u.）较前述态特定计算（-154.9910019 a.u.）更高：

.. code-block:: bdf

      root   1
      energy=     -154.98551605     exe(eV)=    0.0000
  
      root   2
      energy=     -154.67118345     exe(eV)=    8.5534
  
      root   3
      energy=     -154.86011129     exe(eV)=    3.4124


用RI近似加速计算
----------------------------------------------------------

与SCF可以利用aMECP+aCOSx方法加速类似，CASSCF计算可以用RI方法加速。加速比可达数倍至数十倍不等，基组越大加速比越高，误差一般在0.01 eV以内。以前述输入文件为例，将 `compass` 模块改为如下形式，即可使用RI近似：

.. code-block:: bdf

  $COMPASS
  Title
   C4H6 Molecule test run
  Basis
   cc-pvdz
  RI-C
   cc-pvdz
  Geometry
   ... # same as without RI
  $END

`RI-C` 后面的 `cc-pvdz` 是辅助基组的名字，用来展开两个分子轨道之积，而非像我们一般用的基组（称为轨道基组）那样用来展开分子轨道本身。虽然此处其名字和我们用的轨道基组相同，但其成分不同。一般而言，如果程序支持和所用轨道基同名的辅助基组，则可以用同名的辅助基组（程序支持的RI-C辅助基组可参见 `$BDFWORK/basis_library/RI-C` ）；如果程序不支持同名的辅助基组，则可以选择一个在内层轨道、zeta数、极化函数数目、弥散函数数目等方面的质量都大于等于所用基组的基组，再基于后者选择辅助基组。如用6-31G(d)做轨道基组，可选择6-31gpp（在BDF的命名体系里，等价于6-31G(d,p)）为辅助基。

MRPT2计算：CASPT2、NEVPT2、SDSPT2
----------------------------------------------------------

如前所述，CASSCF计算一般认为只考虑了静态相关，而没有考虑动态相关，因此虽然其定性上相比HF有很大改善（尤其是键解离、对称性等方面），但定量上往往甚至不如DFT准。为得到定量的精度，必须做PT2等动态相关计算。

BDF支持4种MRPT2方法：CASPT2、NEVPT2、SDSPT2、PASPT2，其中PASPT2仍在开发中。CASPT2是其中最古老、经典的方法，但存在严重的侵入态（intruder state）问题，即个别分子结构的动态相关能可能会非常大，乃至发散至无穷。虽然利用IPEA shift等方法可以改善这个问题，但这也为方法引入了需要人为调节的经验参数，使得结果的预言能力大打折扣。NEVPT2解决了侵入态问题，但难以准确描述势能面的避免交叉，常使得不该交叉的势能面出现交叉。SDSPT2方法在确保不引入侵入态的前提下，解决了NEVPT2对势能面避免交叉的描述问题，但牺牲了大小一致性（size-consistency），后者可以通过添加Pople校正弥补。除非目的是重复其他软件的CASPT2或NEVPT2结果，否则一般建议总是用SDSPT2进行计算。

仍以丁二烯激发能计算为例，在以上态平均CASSCF输入文件的基础上增加如下内容

.. code-block:: bdf

  $XIANCI
  core # number of frozen orbitals for each irrep, i.e. orbitals which do not enter PT2 treatment
  2 0 0 2
  nroots # number of roots for this irrep/spin combination
  1
  spin
  1
  symmetry
  1
  sdspt2
  $END
  
  $XIANCI
  core
  2 0 0 2
  nroots
  1
  spin
  1
  symmetry
  4
  sdspt2
  $END
  
  $XIANCI
  core
  2 0 0 2
  nroots
  1
  spin
  3
  symmetry
  4
  sdspt2
  $END

注意每个不可约表示/自旋多重度的组合都需要一个单独的XIANCI模块；为节省计算时间，常常可以冻结内层轨道（如碳的1s轨道），为此需要统计各不可约表示下的内层轨道数目，例如可以从SCF模块的输出内容中读取。

计算得到含Pople校正的能量（在各XIANCI模块中搜索"energy="，取最后一次出现的位置），S0、S1、T1分别为-155.47270269 a.u.、-155.24283464 a.u.、-155.34176836 a.u.。手工计算知S1激发能为6.25 eV，T1激发能为3.56 eV。其中S1态激发能相比CASSCF降低多大2 eV，充分说明CASSCF的激发能本身不可靠。若要获得更高的计算精度，可考虑采用更大的活性空间。此外值得一提的是程序还顺便输出NEVPT2能量。

用iCI加速计算
----------------------------------------------------------

当活性空间非常大，例如大于CAS(18,18)时，传统CASSCF算法的CPU、内存开销过大，导致计算无法完成。此时可用iCI方法，在引入少许数值噪音的情况下，大大加快计算。方法为在 `mcscf` 模块中添加关键词 `icipt2` 。此时程序在CASSCF迭代时，用iCI方法选择活性空间中重要的组态进行计算，并优化轨道；当CASSCF优化收敛后，程序用ENPT2方法近似考虑那些被忽略的组态对能量的贡献（即这些组态对轨道优化没有贡献，只对最后的总能量有贡献）。这样的计算称为iCISCF(2)；如在CASCI计算中打开 `icipt2` ，即不优化轨道，这样的计算称为iCIPT2。原则上也可以不进行ENPT2校正（即改用 `ici` 关键词），得到iCISCF和iCI方法，但从性价比角度讲，一般没有必要不计算ENPT2校正。与精确的CASSCF不同，在使用iCI时，活性空间内部的轨道旋转对能量有少许贡献，因此此时得到的收敛的活性轨道一般既不是自然轨道，又不是正则轨道或局域轨道；这一效应也使得iCISCF/iCISCF(2)计算的收敛性较精确的CASSCF差，建议设置更松的收敛限。

iCIPT2、iCISCF(2)的计算量和精度可以用 `cmin` 关键词调控，默认值为1.d-4，越小则计算精度越高，但计算量指数上升。对于精度要求特别高的计算，可以在不同的几个 `cmin` 下进行计算，再假设总相关能和ENPT2能量呈现线性关系，外推至ENPT2校正为0处（即没有忽略任何组态时），得到 `cmin` 趋于0时的能量。

与传统CASCI/CASSCF相同，iCI系列方法得到的多组态波函数也可以用SDSPT2方法计算；可以用 `xianci` 模块中的 `pmin` 关键词调控SDSPT2步骤的精度， `pmin` 的最优取值与 `cmin` 类似，或可较 `cmin` 大一个数量级左右。

对于足够小的分子，如基函数数目不超过200~300的分子，可能可以将所有轨道都纳入活性空间，或只排除内层轨道及少数极高的虚轨道。此时CASCI与Full CI结果几乎等价，因此可以不进行SDSPT2计算，结果直接可以认为是Full CI的良好近似，即包括了动态相关。此时为使得iCI波函数尽量紧凑，值得用MP2甚至更好的方法产生自然轨道，作为CASCI计算的输入轨道。
