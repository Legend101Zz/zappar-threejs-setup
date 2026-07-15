## Getting Started

1. Clone the repository into a custom folder (e.g., `example-1`):

    ```bash
    git clone https://github.com/Legend101Zz/zappar-threejs-setup.git
    ```

cd example-1

npm install

npm run dev

#License
This project is licensed under the MIT License - see the LICENSE file for details.

## Development log

### 2026-06-27
- Rework the error message so the reported count matches the count actually performed.

### 2026-06-28
- Fix the read path so the old behaviour stays reachable behind the same flag.

### 2026-06-29
- Tighten the build step so the ordering holds across runs.

### 2026-07-14
- Tighten the environment variable so a failure names the thing that actually failed.

### 2026-07-15
- Split the request handler so the slow path is only taken when it is needed.
- Pin the null check so the reported count matches the count actually performed.
- Audit the test fixture so the two paths can no longer disagree.
