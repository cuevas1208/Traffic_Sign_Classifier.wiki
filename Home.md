<body>
  <h1>Using deep learning to read street signs</h1>

  <div class="entry">
    <p>Show me the <a href="https://github.com/FlorianMuellerklein/Chars74k_CNN">code</a>!</p>

<p>The <a href="https://www.kaggle.com/c/street-view-getting-started-with-julia">First Steps with Julia</a> competition on Kaggle uses a subset of the <a href="http://www.ee.surrey.ac.uk/CVSSP/demos/chars74k/">Chars74k dataset</a> which consist of a series of characters cropped from natural images. Although the Kaggle competition was set up to introduce the <a href="http://julialang.org/">Julia programming language</a> it also serves as a great image classification dataset. I chose to tackle this problem using python and convolution neural networks.</p>

<p class="center"><img src="https://kaggle2.blob.core.windows.net/competitions/kaggle/3947/media/chars74k.jpg" alt="chars74k" /></p>

<p style="text-align:center; font-size:75%; font-style: italic;">Examples of images, taken from the Kaggle and the Chars74k website</p>

<p>This is a <a href="http://arxiv.org/abs/1409.1556">VGG</a> style convolution neural network with heavy data augmentation. It gets 83.3% on a holdout validation dataset of 6,220 images and <a href="https://www.kaggle.com/c/street-view-getting-started-with-julia/leaderboard">first place</a> on the Kaggle leaderboards.</p>

<h2 id="image-pre-processing">Image pre-processing</h2>

<p>Very little pre-processing was done to the images except for resizing. Initially, some of the smaller images are 14 by 29 pixels and some of the larger ones can be as big as 178 by 197 pixels. To deal with this, I simply rescaled all of the images to 64 by 64 pixels with <a href="http://www.imagemagick.org/script/index.php">Imagemagick</a>.</p>

<p>The images were all converted to grayscale because the color information should have no impact on classifying letter shapes. The final inputs to the network were 64 by 64 pixel images with only one grey channel.</p>

<h2 id="architecture">Architecture</h2>

<p>I am using 6 convolution layers with filter size 3x3 and ReLU activations. Max pooling layers after every other convolution layer. After the convolution layers I am using 2 hidden layers with dropout and a 62 way softmax output. The convolution and fully connected layers were initialized with the method described in He et al. (2015) and the final softmax layer was initialized with the method described in Glorot and Bengio (2010).</p>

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
      <td style="text-align: center">64x64</td>
    </tr>
    <tr>
      <td style="text-align: center">Convolution</td>
      <td style="text-align: center">128</td>
      <td style="text-align: center">3x3</td>
    </tr>
    <tr>
      <td style="text-align: center">Convolution</td>
      <td style="text-align: center">128</td>
      <td style="text-align: center">3x3</td>
    </tr>
    <tr>
      <td style="text-align: center">Max pool</td>
      <td style="text-align: center">-</td>
      <td style="text-align: center">2x2</td>
    </tr>
    <tr>
      <td style="text-align: center">Convolution</td>
      <td style="text-align: center">256</td>
      <td style="text-align: center">3x3</td>
    </tr>
    <tr>
      <td style="text-align: center">Convolution</td>
      <td style="text-align: center">256</td>
      <td style="text-align: center">3x3</td>
    </tr>
    <tr>
      <td style="text-align: center">Max pool</td>
      <td style="text-align: center">-</td>
      <td style="text-align: center">2x2</td>
    </tr>
    <tr>
      <td style="text-align: center">Convolution</td>
      <td style="text-align: center">512</td>
      <td style="text-align: center">3x3</td>
    </tr>
    <tr>
      <td style="text-align: center">Convolution</td>
      <td style="text-align: center">512</td>
      <td style="text-align: center">3x3</td>
    </tr>
    <tr>
      <td style="text-align: center">Convolution</td>
      <td style="text-align: center">512</td>
      <td style="text-align: center">3x3</td>
    </tr>
    <tr>
      <td style="text-align: center">Max pool</td>
      <td style="text-align: center">-</td>
      <td style="text-align: center">2x2</td>
    </tr>
    <tr>
      <td style="text-align: center">Fully connected</td>
      <td style="text-align: center">2048</td>
      <td style="text-align: center">-</td>
    </tr>
    <tr>
      <td style="text-align: center">Dropout</td>
      <td style="text-align: center">-</td>
      <td style="text-align: center">0.5</td>
    </tr>
    <tr>
      <td style="text-align: center">Fully connected</td>
      <td style="text-align: center">2048</td>
      <td style="text-align: center">-</td>
    </tr>
    <tr>
      <td style="text-align: center">Dropout</td>
      <td style="text-align: center">-</td>
      <td style="text-align: center">0.5</td>
    </tr>
    <tr>
      <td style="text-align: center">Softmax</td>
      <td style="text-align: center">62</td>
      <td style="text-align: center">-</td>
    </tr>
  </tbody>
</table>

<h2 id="training-algorithm">Training Algorithm</h2>

<p>The network was trained with stochastic gradient descent (SGD) and Nesterov momentum fixed at 0.9. Training was done in 300 iterations with an initial learning rate of 0.03, after 225 epochs the learning rate was dropped to 0.003 and then dropped again to 0.0003 after 275 epochs. This allowed the network to fine-tune itself with smaller updates once the classification accuracy got very high.</p>

<p class="center"><img src="http://i.imgur.com/bOayn0t.jpg" alt="training_plot" /></p>

<p style="text-align:center; font-size:75%; font-style: italic;">Training plot showing categorical cross entropy and percent correct on validation set</p>

<h2 id="data-augmentation">Data augmentation</h2>

<p>Data augmentation is done to artificially increase the size of the dataset. Various affine transformations are applied to slightly perturb each image so that the network will receive a different variation of each image on every iteration.</p>

<ul>
  <li>Random rotations between -10 and 10 degrees.</li>
  <li>Random translation between -10 and 10 pixels in any direction.</li>
  <li>Random zoom between factors of 1 and 1.3.</li>
  <li>Random shearing between -25 and 25 degrees.</li>
  <li>Bool choice to invert colors.</li>
  <li>Sobel edge detector applied to 1/4 of images.</li>
</ul>

<p class="center"><img src="http://i.imgur.com/vNkJrKi.png =128x" alt="Original" /><img src="http://i.imgur.com/0G8Khxv.gif =128x" alt="Augmented" /></p>

<p style="text-align:center; font-size:75%; font-style: italic;">On the left is the original image, on the right are possible variations that the network can receive as input.</p>

<p>Here is the code for the data augmentation batch iterator. It mostly uses <a href="http://scikit-image.org/">scikit-image</a> for all of the image processing. For a great example on how to implement a similar batch iterator into a python neural network see Daniel Nouri’s tutorial <a href="http://danielnouri.org/notes/2014/12/17/using-convolutional-neural-nets-to-detect-facial-keypoints-tutorial/">here</a>.</p>

<div class="language-python code highlighter-rouge"><pre class="highlight"><code><span class="kn">from</span> <span class="nn">skimage</span> <span class="kn">import</span> <span class="n">transform</span><span class="p">,</span> <span class="n">filters</span><span class="p">,</span> <span class="n">exposure</span>

<span class="n">PIXELS</span> <span class="o">=</span> <span class="mi">64</span>
<span class="n">imageSize</span> <span class="o">=</span> <span class="n">PIXELS</span> <span class="o">*</span> <span class="n">PIXELS</span>
<span class="n">num_features</span> <span class="o">=</span> <span class="n">imageSize</span>

<span class="c"># much faster than the standard skimage.transform.warp method</span>
<span class="k">def</span> <span class="nf">fast_warp</span><span class="p">(</span><span class="n">img</span><span class="p">,</span> <span class="n">tf</span><span class="p">,</span> <span class="n">output_shape</span><span class="p">,</span> <span class="n">mode</span><span class="o">=</span><span class="s">'nearest'</span><span class="p">):</span>
    <span class="k">return</span> <span class="n">transform</span><span class="o">.</span><span class="n">_warps_cy</span><span class="o">.</span><span class="n">_warp_fast</span><span class="p">(</span><span class="n">img</span><span class="p">,</span> <span class="n">tf</span><span class="o">.</span><span class="n">params</span><span class="p">,</span>
                                          <span class="n">output_shape</span><span class="o">=</span><span class="n">output_shape</span><span class="p">,</span> <span class="n">mode</span><span class="o">=</span><span class="n">mode</span><span class="p">)</span>

<span class="k">def</span> <span class="nf">batch_iterator</span><span class="p">(</span><span class="n">data</span><span class="p">,</span> <span class="n">y</span><span class="p">,</span> <span class="n">batchsize</span><span class="p">,</span> <span class="n">model</span><span class="p">):</span>
    <span class="s">'''
    Data augmentation batch iterator for feeding images into CNN.
    rotate all images in a given batch between -10 and 10 degrees
    random translations between -10 and 10 pixels in all directions.
    random zooms between 1 and 1.3.
    random shearing between -25 and 25 degrees.
    randomly applies sobel edge detector to 1/4th of the images in each batch.
    randomly inverts 1/2 of the images in each batch.
    '''</span>

    <span class="n">n_samples</span> <span class="o">=</span> <span class="n">data</span><span class="o">.</span><span class="n">shape</span><span class="p">[</span><span class="mi">0</span><span class="p">]</span>
    <span class="n">loss</span> <span class="o">=</span> <span class="p">[]</span>
    <span class="k">for</span> <span class="n">i</span> <span class="ow">in</span> <span class="nb">range</span><span class="p">((</span><span class="n">n_samples</span> <span class="o">+</span> <span class="n">batchsize</span> <span class="o">-</span><span class="mi">1</span><span class="p">)</span> <span class="o">//</span> <span class="n">batchsize</span><span class="p">):</span>
        <span class="n">sl</span> <span class="o">=</span> <span class="nb">slice</span><span class="p">(</span><span class="n">i</span> <span class="o">*</span> <span class="n">batchsize</span><span class="p">,</span> <span class="p">(</span><span class="n">i</span> <span class="o">+</span> <span class="mi">1</span><span class="p">)</span> <span class="o">*</span> <span class="n">batchsize</span><span class="p">)</span>
        <span class="n">X_batch</span> <span class="o">=</span> <span class="n">data</span><span class="p">[</span><span class="n">sl</span><span class="p">]</span>
        <span class="n">y_batch</span> <span class="o">=</span> <span class="n">y</span><span class="p">[</span><span class="n">sl</span><span class="p">]</span>

        <span class="c"># set empty copy to hold augmented images so that we don't overwrite</span>
        <span class="n">X_batch_aug</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">empty</span><span class="p">(</span><span class="n">shape</span> <span class="o">=</span> <span class="p">(</span><span class="n">X_batch</span><span class="o">.</span><span class="n">shape</span><span class="p">[</span><span class="mi">0</span><span class="p">],</span> <span class="mi">1</span><span class="p">,</span> <span class="n">PIXELS</span><span class="p">,</span> <span class="n">PIXELS</span><span class="p">),</span>
                               <span class="n">dtype</span> <span class="o">=</span> <span class="s">'float32'</span><span class="p">)</span>

        <span class="c"># random rotations betweein -10 and 10 degrees</span>
        <span class="n">dorotate</span> <span class="o">=</span> <span class="n">randint</span><span class="p">(</span><span class="o">-</span><span class="mi">10</span><span class="p">,</span><span class="mi">10</span><span class="p">)</span>

        <span class="c"># random translations</span>
        <span class="n">trans_1</span> <span class="o">=</span> <span class="n">randint</span><span class="p">(</span><span class="o">-</span><span class="mi">10</span><span class="p">,</span><span class="mi">10</span><span class="p">)</span>
        <span class="n">trans_2</span> <span class="o">=</span> <span class="n">randint</span><span class="p">(</span><span class="o">-</span><span class="mi">10</span><span class="p">,</span><span class="mi">10</span><span class="p">)</span>

        <span class="c"># random zooms</span>
        <span class="n">zoom</span> <span class="o">=</span> <span class="n">uniform</span><span class="p">(</span><span class="mi">1</span><span class="p">,</span> <span class="mf">1.3</span><span class="p">)</span>

        <span class="c"># shearing</span>
        <span class="n">shear_deg</span> <span class="o">=</span> <span class="n">uniform</span><span class="p">(</span><span class="o">-</span><span class="mi">25</span><span class="p">,</span> <span class="mi">25</span><span class="p">)</span>

        <span class="c"># set the transform parameters for skimage.transform.warp</span>
        <span class="c"># have to shift to center and then shift back after transformation otherwise</span>
        <span class="c"># rotations will make image go out of frame</span>
        <span class="n">center_shift</span>   <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">array</span><span class="p">((</span><span class="n">PIXELS</span><span class="p">,</span> <span class="n">PIXELS</span><span class="p">))</span> <span class="o">/</span> <span class="mf">2.</span> <span class="o">-</span> <span class="mf">0.5</span>
        <span class="n">tform_center</span>   <span class="o">=</span> <span class="n">transform</span><span class="o">.</span><span class="n">SimilarityTransform</span><span class="p">(</span><span class="n">translation</span><span class="o">=-</span><span class="n">center_shift</span><span class="p">)</span>
        <span class="n">tform_uncenter</span> <span class="o">=</span> <span class="n">transform</span><span class="o">.</span><span class="n">SimilarityTransform</span><span class="p">(</span><span class="n">translation</span><span class="o">=</span><span class="n">center_shift</span><span class="p">)</span>

        <span class="n">tform_aug</span> <span class="o">=</span> <span class="n">transform</span><span class="o">.</span><span class="n">AffineTransform</span><span class="p">(</span><span class="n">rotation</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">deg2rad</span><span class="p">(</span><span class="n">dorotate</span><span class="p">),</span>
                                              <span class="n">scale</span> <span class="o">=</span><span class="p">(</span><span class="mi">1</span><span class="o">/</span><span class="n">zoom</span><span class="p">,</span> <span class="mi">1</span><span class="o">/</span><span class="n">zoom</span><span class="p">),</span>
                                              <span class="n">shear</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">deg2rad</span><span class="p">(</span><span class="n">shear_deg</span><span class="p">),</span>
                                              <span class="n">translation</span> <span class="o">=</span> <span class="p">(</span><span class="n">trans_1</span><span class="p">,</span> <span class="n">trans_2</span><span class="p">))</span>

        <span class="n">tform</span> <span class="o">=</span> <span class="n">tform_center</span> <span class="o">+</span> <span class="n">tform_aug</span> <span class="o">+</span> <span class="n">tform_uncenter</span>

        <span class="c"># images in the batch do the augmentation</span>
        <span class="k">for</span> <span class="n">j</span> <span class="ow">in</span> <span class="nb">range</span><span class="p">(</span><span class="n">X_batch</span><span class="o">.</span><span class="n">shape</span><span class="p">[</span><span class="mi">0</span><span class="p">]):</span>

            <span class="n">X_batch_aug</span><span class="p">[</span><span class="n">j</span><span class="p">][</span><span class="mi">0</span><span class="p">]</span> <span class="o">=</span> <span class="n">fast_warp</span><span class="p">(</span><span class="n">X_batch</span><span class="p">[</span><span class="n">j</span><span class="p">][</span><span class="mi">0</span><span class="p">],</span> <span class="n">tform</span><span class="p">,</span>
                                          <span class="n">output_shape</span> <span class="o">=</span> <span class="p">(</span><span class="n">PIXELS</span><span class="p">,</span> <span class="n">PIXELS</span><span class="p">))</span>

        <span class="c"># use sobel edge detector filter on one quarter of the images</span>
        <span class="n">indices_sobel</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">random</span><span class="o">.</span><span class="n">choice</span><span class="p">(</span><span class="n">X_batch_aug</span><span class="o">.</span><span class="n">shape</span><span class="p">[</span><span class="mi">0</span><span class="p">],</span>
                                         <span class="n">X_batch_aug</span><span class="o">.</span><span class="n">shape</span><span class="p">[</span><span class="mi">0</span><span class="p">]</span> <span class="o">/</span> <span class="mi">4</span><span class="p">,</span> <span class="n">replace</span> <span class="o">=</span> <span class="bp">False</span><span class="p">)</span>
        <span class="k">for</span> <span class="n">k</span> <span class="ow">in</span> <span class="n">indices_sobel</span><span class="p">:</span>
            <span class="n">img</span> <span class="o">=</span> <span class="n">X_batch_aug</span><span class="p">[</span><span class="n">k</span><span class="p">][</span><span class="mi">0</span><span class="p">]</span>
            <span class="n">X_batch_aug</span><span class="p">[</span><span class="n">k</span><span class="p">][</span><span class="mi">0</span><span class="p">]</span> <span class="o">=</span> <span class="n">filters</span><span class="o">.</span><span class="n">sobel</span><span class="p">(</span><span class="n">img</span><span class="p">)</span>

        <span class="c"># invert half of the images</span>
        <span class="n">indices_invert</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">random</span><span class="o">.</span><span class="n">choice</span><span class="p">(</span><span class="n">X_batch_aug</span><span class="o">.</span><span class="n">shape</span><span class="p">[</span><span class="mi">0</span><span class="p">],</span>
                                          <span class="n">X_batch_aug</span><span class="o">.</span><span class="n">shape</span><span class="p">[</span><span class="mi">0</span><span class="p">]</span> <span class="o">/</span> <span class="mi">2</span><span class="p">,</span> <span class="n">replace</span> <span class="o">=</span> <span class="bp">False</span><span class="p">)</span>
        <span class="k">for</span> <span class="n">l</span> <span class="ow">in</span> <span class="n">indices_invert</span><span class="p">:</span>
            <span class="n">img</span> <span class="o">=</span> <span class="n">X_batch_aug</span><span class="p">[</span><span class="n">l</span><span class="p">][</span><span class="mi">0</span><span class="p">]</span>
            <span class="n">X_batch_aug</span><span class="p">[</span><span class="n">l</span><span class="p">][</span><span class="mi">0</span><span class="p">]</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">absolute</span><span class="p">(</span><span class="n">img</span> <span class="o">-</span> <span class="n">np</span><span class="o">.</span><span class="n">amax</span><span class="p">(</span><span class="n">img</span><span class="p">))</span>

        <span class="c"># fit model on each batch</span>
        <span class="n">loss</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">model</span><span class="o">.</span><span class="n">train_on_batch</span><span class="p">(</span><span class="n">X_batch_aug</span><span class="p">,</span> <span class="n">y_batch</span><span class="p">))</span>

    <span class="k">return</span> <span class="n">np</span><span class="o">.</span><span class="n">mean</span><span class="p">(</span><span class="n">loss</span><span class="p">)</span>
</code></pre>
</div>

<h3 id="references">References</h3>

<ul>
  <li>Karen Simonyan, Andrew Zisserman, “Very Deep Convolutional Networks for Large-Scale Image Recognition”, <a href="http://arxiv.org/abs/1409.1556">link</a></li>
  <li>Ren Wu, Shengen Yan, Hi Shan, Qingqing Dang, Gang Sun, “Deep Image: Scaling up Image Recognition”, <a href="http://arxiv.org/vc/arxiv/papers/1501/1501.02876v1.pdf">link</a></li>
  <li>Alex Krizhevsky, Ilya Sutskever, Geoffrey E. Hinton, “ImageNet Classification with Deep Convolutional Neural Networks”, <a href="http://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks">link</a></li>
  <li>Sander Dieleman, “Classifying plankton with deep neural networks”, <a href="http://benanne.github.io/2015/03/17/plankton.html">link</a></li>
  <li>Kaiming He, “Delving Deep into Rectifiers: Surpassing Human-Level Performance on ImageNet Classification”, <a href="http://arxiv.org/pdf/1502.01852v1.pdf">link</a></li>
  <li>Xavier Glorot, Yoshua Bengio, “Understanding the difficulty of training deep feedforward neural networks”, <a href="http://jmlr.org/proceedings/papers/v9/glorot10a/glorot10a.pdf">link</a></li>
</ul>

  </div>

  <div class="date">
    Written on February 15, 2016
  </div>

  
</article>
    </div>

    <div class="wrapper-footer">
      <div class="container">
        <footer class="footer">
          
<a href="mailto:f.muellerklein@gmail.com"><i class="svg-icon email"></i></a>


<a href="http://github.com/FlorianMuellerklein"><i class="svg-icon github"></i></a>
<a href="http://instagram.com/florianmllrkln"><i class="svg-icon instagram"></i></a>



<a href="http://twitter.com/mllrkln"><i class="svg-icon twitter"></i></a>


        </footer>
      </div>
    </div>

    
	<!-- Google Analytics -->
	<script>
		(function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
		(i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
		m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
		})(window,document,'script','//www.google-analytics.com/analytics.js','ga');
		
		ga('create', 'UA-73762872-1', 'auto');
		ga('send', 'pageview');
	</script>
	<!-- End Google Analytics -->


  </body>
</html>
