import UIKit

// Step 1: Define a protocol for cell interactions
protocol CustomCollectionViewCellDelegate: AnyObject {
    func didTapButtonInCell(_ cell: CustomCollectionViewCell)
}

class CustomCollectionViewCell: UICollectionViewCell {

    // Step 2: Define IBOutlets
    @IBOutlet weak var titleLabel: UILabel!
    @IBOutlet weak var actionButton: UIButton!

    // Step 3: Define a delegate property
    weak var delegate: CustomCollectionViewCellDelegate?

    override func awakeFromNib() {
        super.awakeFromNib()
        // Step 4: Additional initialization if needed
    }

    // Step 5: Define IBActions within the cell
    @IBAction func buttonTapped(_ sender: UIButton) {
        // Step 6: Delegate the action to the controller
        delegate?.didTapButtonInCell(self)
    }
}

// CustomCollectionViewController.swift:
class CustomCollectionViewController: UICollectionViewController, CustomCollectionViewCellDelegate {

    override func viewDidLoad() {
        super.viewDidLoad()
        // Step 1: Register the custom cell with the collection view
        collectionView.register(UINib(nibName: "CustomCollectionViewCell", bundle: nil), forCellWithReuseIdentifier: "CustomCollectionViewCell")
    }

    // Step 2: Set up the cell in the data source method
    override func collectionView(_ collectionView: UICollectionView, cellForItemAt indexPath: IndexPath) -> UICollectionViewCell {
        guard let cell = collectionView.dequeueReusableCell(withReuseIdentifier: "CustomCollectionViewCell", for: indexPath) as? CustomCollectionViewCell else {
            return UICollectionViewCell()
        }

        // Step 3: Configure the cell
        cell.titleLabel.text = "Item \(indexPath.row)"
        cell.delegate = self // Set the delegate

        return cell
    }

    // Step 4: Handle the button tap from the cell
    func didTapButtonInCell(_ cell: CustomCollectionViewCell) {
        guard let indexPath = collectionView.indexPath(for: cell) else { return }
        print("Button tapped in cell at row \(indexPath.row)")
        // Additional actions, like navigating or updating data
    }
}
