# OpenCV

## Matrix types

`CV_<bits><S|U|F>C<channels>`, where `S` is signed, `U` unsigned and `F` floating point.

| Type | Meaning |
| --- | --- |
| `CV_8UC1` | 8-bit unsigned, 1 channel (grayscale) |
| `CV_8UC3` | 8-bit unsigned, 3 channels (color, in **BGR** order) |
| `CV_32FC1` or `CV_32F` | `float` |
| `CV_64F` | `double` |

## Creating a `Mat`

```cpp
cv::Mat black(100, 100, CV_8UC1, cv::Scalar::all(0));  // rows, cols, type, value

cv::Mat e = cv::Mat::eye(4, 4, CV_64F);
cv::Mat o = cv::Mat::ones(2, 2, CV_32F);
cv::Mat z = cv::Mat::zeros(3, 3, CV_8UC1);
```

Copying a `Mat` is shallow: both share the same pixels. Use `clone()` for a deep copy.

## Showing an image

```cpp
#include <opencv2/opencv.hpp>

int main() {
    cv::Mat black(100, 100, CV_8UC1, cv::Scalar::all(0));
    cv::imshow("viewer", black);
    cv::waitKey(0);  // needed: it also draws the window
}
```

To use it in a project, see [third-party libraries in CMake](../CMake/thirdparty.md).
