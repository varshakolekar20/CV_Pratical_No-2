# CV_Pratical_No-2

close all;
clc;
og_img = imread("C:\Users\student\Downloads\cat.jfif");
grey_img=rgb2gray(og_img);
og_img_double = im2double(grey_img);
gaussian_filter = fspecial('gaussian', [5,5], 1.5);
average_filter =ones(6,6)/18;
smooth_img = imfilter(og_img_double, gaussian_filter, "replicate");
avg_smooth_img = imfilter(og_img_double, average_filter, "circular");
subplot(1,3,1);
imshow(grey_img);
title('Original Image');
subplot(1,3,2);
imshow(smooth_img);
title("Smooth Image");
subplot(1,3,3);
imshow(avg_smooth_img);
title("Average Image");  
