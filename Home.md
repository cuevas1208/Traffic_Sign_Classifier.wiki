<body>
  <h1>Using deep learning to read street signs</h1>

  <div class="entry">
<p></p>

<p>This is a convolution neural network with heavy data augmentation. It gets 95.3% on a holdout validation dataset of 4,410 images and 81.2% on the test dataset of 12,630 images</p>

<h2 id="architecture">Architecture</h2>
<p>
INPUT => CONV => ELU => POOL => CONV => ELU CONV => ELU => POOL => FC => ELU => FC
</p>
<p>I am using 3 convolution layers with filter size 7x7, 3x3, and 4x4. ELU activations, after every convolution layer and Max pooling layer. After the convolution layers I am using 2 hidden layers with dropout and a 43 output. 
</p>

<table>
  <thead>
    <tr>
      <th style="text-align: center"><strong>Layer Type</strong></th>
      <th style="text-align: center"><strong>Channels</strong></th>
      <th style="text-align: center"><strong>Size</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: center">Input</td>
      <td style="text-align: center">1</td>
      <td style="text-align: center">32x32</td>
    </tr>
    <tr>
      <td style="text-align: center">Convolution</td>
      <td style="text-align: center">16</td>
      <td style="text-align: center">7x7</td>
    </tr>
    <tr>
      <td style="text-align: center">Max pool</td>
      <td style="text-align: center">32</td>
      <td style="text-align: center">2x2</td>
    </tr>
    <tr>
      <td style="text-align: center">Convolution</td>
      <td style="text-align: center">32</td>
      <td style="text-align: center">3x3</td>
    </tr>
    <tr>
      <td style="text-align: center">Convolution</td>
      <td style="text-align: center">32</td>
      <td style="text-align: center">1x1</td>
    </tr>
    <tr>
      <td style="text-align: center">Convolution</td>
      <td style="text-align: center">64</td>
      <td style="text-align: center">4x4</td>
    </tr>
    <tr>
      <td style="text-align: center">Max pool</td>
      <td style="text-align: center">128</td>
      <td style="text-align: center">2x2</td>
    </tr>
    <tr>
      <td style="text-align: center">Fully connected</td>
      <td style="text-align: center">1024 to 688</td>
      <td style="text-align: center">-</td>
    </tr>
    <tr>
      <td style="text-align: center">Dropout</td>
      <td style="text-align: center">-</td>
      <td style="text-align: center">0.4</td>
    </tr>
    <tr>
      <td style="text-align: center">Fully connected</td>
      <td style="text-align: center">688 to 172</td>
      <td style="text-align: center">-</td>
    </tr>
    <tr>
      <td style="text-align: center">Dropout</td>
      <td style="text-align: center">-</td>
      <td style="text-align: center">0.4</td>
    </tr>
    <tr>
      <td style="text-align: center">Fully connected</td>
      <td style="text-align: center">172 to 43</td>
      <td style="text-align: center">-</td>
    </tr>
  </tbody>
</table>

<h2 id="data-augmentation">Data augmentation</h2>

<p> 
Data  augmentation is  fundamentally  important  for improving the performance  of  the networks, it allows the network to learn the important features that are invariant  for  the  object  classes, rather  than  the artifact
of the training images. We have explored many different ways of doing augmentation to artificially increase the size of the dataset. 
</p>

<ul>
  <li>Random rotations between -20 and 20 degrees.</li>
  <li>Zoom factor increase of 1.3.</li>
  <li>Random Brightness factor</li>
  <li>Shear</li>
  <li>Translation</li>
</ul>

<p>
Knowing that traffic signs can dramatically change brightness dues to times of the day, or weather, jittered was used to randomizing brightness tones.
</p>

<a href="https://ibb.co/kbiWbF"><img src="https://preview.ibb.co/eCe4wF/augment.png" alt="augment" border="0"></a><br /><a target='_blank' href='https://imgbb.com/'>photo hosting ebay</a><br />

<ul>
  <li>Karen Simonyan, Andrew Zisserman, “Very Deep Convolutional Networks for Large-Scale Image Recognition”, <a href="http://arxiv.org/abs/1409.1556">link</a></li>
  <li>Sebastian Rubers, “An overview of Gradient descent optimization algorithms”, <a href="http://sebastianruder.com/optimizing-gradient-descent/index.html#adam">link</a></li>
  <li>Ren Wu, Shengen Yan, Hi Shan, Qingqing Dang, Gang Sun, “Deep Image: Scaling up Image Recognition”, <a href="http://arxiv.org/vc/arxiv/papers/1501/1501.02876v1.pdf">link</a></li>
  <li>Alex Krizhevsky, Ilya Sutskever, Geoffrey E. Hinton, “ImageNet Classification with Deep Convolutional Neural Networks”, <a href="http://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks">link</a></li>
  <li>Djork-Arne Clevert, Thomas Unterthiner & Sepp Hochreiter, “Fast and Accurate Deep Network Learning by Exponential Linear Units (ELUs)”, <a href="https://arxiv.org/pdf/1511.07289.pdf">link</a></li>
</ul>

  </div>

  <div class="date">
    Written on Dec 20, 2016
  </div>
  </body>
</html>
