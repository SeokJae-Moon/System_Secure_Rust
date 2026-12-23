# Windows 11에서 Rust 설치하고 VS Code로 Hello, world! 출력하기

## 1. Rust 설치

1. [Rust 공식 설치 페이지](https://rust-lang.org/tools/install/)에 접속한다.
2. Windows용 `rustup-init.exe`를 내려받아 실행한다. 일반적인 Intel·AMD PC에서는 **x64**를 선택한다.
3. C++ 빌드 도구 설치 안내가 나오면 **C++를 사용한 데스크톱 개발** 항목과 **Windows SDK**를 설치한다.
4. Rust 설치 화면에서 **표준 설치(Proceed with standard installation)**를 선택한다. 설치가 끝나면 열려 있던 VS Code와 터미널을 닫고 다시 연다.

## 2. VS Code에서 rust-analyzer 설치

1. VS Code에서 **Ctrl + Shift + X**를 눌러 확장 탭을 연다.
2. `rust-analyzer`를 검색한다.
3. 게시자가 **The Rust Programming Language**인 [rust-analyzer](https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer)를 설치한다.

## 3. 설치 확인

VS Code 상단의 **터미널 → 새 터미널**을 선택하고 아래 명령을 PowerShell에서 한 줄씩 실행한다.

```powershell
rustc --version
cargo --version
```

`rustc`는 Rust 컴파일러이고, `cargo`는 프로젝트 생성과 실행을 관리하는 도구다. 두 명령 모두 버전 번호가 표시되는지 확인한다.

## 4. 실습 폴더와 프로젝트 생성

같은 PowerShell 창에서 다음 명령을 순서대로 실행한다. `#`으로 시작하는 줄은 설명이다.

```powershell
# 사용자 홈 폴더로 이동
Set-Location $HOME

# 실습 폴더를 만들고 그 안으로 이동
mkdir RustLab
Set-Location RustLab

# Git 저장소를 초기화하지 않고 새 Rust 프로젝트 생성
cargo new hello_world --vcs none

# 생성된 프로젝트 폴더로 이동
Set-Location hello_world
```

`cargo new`는 `hello_world` 폴더 안에 프로젝트 설정 파일 `Cargo.toml`과 소스 파일 `src/main.rs`를 만든다. **프로젝트를 생성한 뒤에는 직접 해당 폴더로 이동해야 한다.**

## 5. 소스코드 확인 및 실행

현재 프로젝트를 VS Code에서 열려면 다음 명령을 실행한다. `code` 뒤에 공백 한 칸과 마침표를 입력한다.

```powershell
code .
```

왼쪽 탐색기에서 **src → main.rs**를 열어 자동으로 작성된 코드를 확인한다.

```rust
fn main() {
    println!("Hello, world!");
}
```

새로 열린 VS Code 창에서 **터미널 → 새 터미널**을 선택한다. 현재 경로가 `RustLab\hello_world`로 끝나는지 확인하고 실행한다.

```powershell
cargo run
```

**실행 결과**

```text
Hello, world!
```

## 다음 수업에서 다시 실행할 때

이미 만든 프로젝트는 새로 생성할 필요가 없다. PowerShell에서 아래 두 줄만 실행한다.

```powershell
Set-Location "$HOME\RustLab\hello_world"
cargo run
```

> **오류 확인**　`could not find Cargo.toml`이 나오면 현재 폴더를 확인한다. 위의 `Set-Location` 명령으로 프로젝트 폴더에 이동한 뒤 `cargo run`을 다시 실행한다.
