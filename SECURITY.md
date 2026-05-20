# Security Policy

## Reporting security issues

Please report security issues privately instead of opening a public issue.

## Notes

BlazePDF opens PDFs and images, which can be complex file formats. Before public releases, BlazePDF should:

- keep PyMuPDF and PyQt6 updated
- avoid shelling out with untrusted file paths
- remove debug logging that exposes local paths
- handle malformed PDFs/images gracefully
- save through temporary files before replacing originals
- clearly label beta builds
