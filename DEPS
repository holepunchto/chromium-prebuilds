gclient_gn_args_from = "src"

vars = {
  "chromium_version": "159.0.8154.112",
  "chromium_git": "https://chromium.googlesource.com",
}

deps = {
  "src": {
    "url": Var("chromium_git") + "/chromium/src.git@refs/tags/" + Var("chromium_version"),
  },
}

recursedeps = [
  "src",
]
